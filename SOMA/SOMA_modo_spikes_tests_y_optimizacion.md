# Soma — Modo `--spikes`: implementación, tests y optimización

**Proyecto:** Soma (simulación neuronal) — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Entorno de referencia:** Intel i5-2430M (la evaluación de rendimiento previa se hizo en esa máquina; los tiempos absolutos varían con la carga del sistema, por eso se reportan medianas y rangos).

---

## 1. Problema que se resolvió

El runtime C de Soma es rápido en cómputo, pero la salida CSV completa era el cuello de botella real: en la evaluación previa, 1M de pasos tardaban ~1.27 s de los cuales ~8 ms eran cómputo y ~99 % era `fprintf`/E/S. Escribir una fila por paso de tiempo no escala para simulaciones largas.

**Solución implementada:** un modo de salida por eventos, `--spikes`, que escribe **solo los tiempos en que ocurre un spike**, sin traza de voltaje.

## 2. Implementación

### API en la capa `sim` (`src/runtime/sim.h`, `src/runtime/sim.c`)

Se añadieron variantes explícitas con un flag `spikes_only`, manteniendo las funciones originales como wrappers con `spikes_only = 0` para no romper tests ni el codegen existente:

| Función nueva | Equivalente previo |
|---|---|
| `sim_run_lif_ex(out, n, duration_ms, dt_ms, spikes_only)` | `sim_run_lif` |
| `sim_run_izh_ex(out, n, duration_ms, dt_ms, spikes_only)` | `sim_run_izh` |
| `sim_run_pair_ex(out, cfg, result, spikes_only)` | `sim_run_pair` |

No se añadió ningún campo a `PairConfig`, a propósito: varios tests y el codegen construyen `PairConfig` campo a campo, y un campo nuevo quedaría sin inicializar en esos sitios.

### CLI (`src/runtime/main.c`)

Flag `--spikes` en los tres comandos (`lif`, `izh`, `two`), documentado en `--help`. El resumen por stdout/stderr y el comportamiento con `--out -` no cambian: con `--out -` los spikes van a stdout y el resumen a stderr.

### Formatos de salida del modo `--spikes`

Una neurona (`lif` / `izh`), una fila por spike:

```
time_ms
18.300000
40.300000
```

Par de neuronas (`two`), solo filas con al menos un spike:

```
time_ms,pre_spike,post_spike
18.400000,1,0
23.400000,0,1
```

## 3. Corrección detectada de paso: doble conteo en el par `basic`

En `sim_run_pair`, rama basic, el spike presináptico se contaba **dos veces** (al programar la entrega sináptica y otra vez tras integrar). El CLI anunciaba `pre 8 spikes` cuando en realidad había 4. Se eliminó el segundo incremento; el conteo ahora es el real (`pre 4, post 4` con los parámetros por defecto). El resto del orden de operaciones no se tocó, porque los tests de retardo ya validaban ese comportamiento.

## 4. Tests

### 4.1 Nuevos tests de C — `tests/test_synapse.c` (`test_spikes_only_modes`)

- **LIF:** el conteo devuelto en modo spikes iguala al del modo completo; cada fila es un tiempo, estrictamente creciente y sin comas.
- **LIF silenciosa** (`i_ext = 0`): el fichero contiene solo la cabecera.
- **Izhikevich** (`i_ext = 10`): filas == conteo devuelto.
- **Par basic y chemical:** la suma por columna del fichero (`pre_spike`, `post_spike`) iguala `PairResult`, ninguna fila sin spike, tiempos crecientes.

### 4.2 Nuevos tests de CLI — `tests/test_cli.sh` (corre dentro de `make test`)

- Silencios en `--spikes` (solo cabecera) y filas de Izhikevich activo.
- **Equivalencia exacta** por `diff`: tiempos `--spikes` == tiempos con `spike=1` del CSV completo (LIF).
- Par chemical en modo spikes: sumas por columna `4,20` (regresión fijada).
- `--out -`: la primera línea por stdout es la cabecera `time_ms`.

### 4.3 Fallos encontrados por los tests y su arreglo

El ciclo fue: tests → fallos → diagnóstico → arreglo → re-ejecución.

1. **`test_pair_chemical_delayed` usaba `cfg.dt_ms` sin inicializar.**
   El test pasaba solo porque la basura de la pila en ese hueco casualmente contenía un valor positivo plausible. Al endurecer el test con `memset(&cfg, 0, …)`, `dt_ms` quedó a 0, la validación de `sim_run_pair` lo rechazó correctamente (`rc = -1`) y el test falló.
   **Arreglo:** el test ahora inicializa a cero la configuración y asigna `cfg.dt_ms = 0.1` (también se aplicó `memset` en el test del par basic, que tenía `reversal_mv` igualmente sin inicializar).

2. **El test nuevo de Izhikevich olvidaba fijar `i_ext`.**
   `izh_init` deja `i_ext = 0`, así que la neurona nunca disparaba (`spk > 0` falló).
   **Arreglo:** `n.i_ext = 10.0` en el test, igual que hace el CLI.

   En ambos casos el fallo era del test, no del runtime; el runtime se comportó correctamente una vez corregidos.

### 4.4 Verificaciones adicionales ejecutadas

- **Equivalencia completo ↔ `--spikes`** en los 4 escenarios (LIF, Izhikevich, par basic, par chemical): los tiempos/filas coinciden exactamente.
- **Bordes por CLI:** neuronas silenciosas (solo cabecera), `--out -`, opción desconocida (rc=2), `--duration 0` / `--dt 0` (rc=2), valor no numérico (rc=2), sinapsis chemical con `tau_decay ≤ tau_rise` (rc=2, sin crear fichero).
- **ASan/UBSan limpios:** tests C y los 4 escenarios CLI compilados con `-fsanitize=address,undefined` sin reportes.
- **Barrido de estrés:** LIF con `i_ext` ∈ {−50, 0, 10, 100, 250, 1000} pA e Izhikevich con `i_ext` ∈ {−10, 0, 5, 10, 20}, más un `dt=0.3` que no divide exacto: tiempos siempre monótonos y dentro de la duración.
- Se eliminó un resto sin seguimiento `tests/test_synapse.py` (un comentario suelto, no un test).

## 5. Resultados de rendimiento

Benchmark: `lif --i-ext 250 --dt 0.1 --duration 100000` (1M de pasos), misma máquina.

| Modo | Tiempo | Tamaño de salida |
|---|---|---|
| CSV completo | 1.369 s (corrida única); mediana de 3: 2.056 s | 25 888 946 B (1 000 002 filas) |
| `--spikes` | 0.014 s (corrida única); mediana de 3: 0.016 s | 58 590 B (4 546 filas) |

Es decir, en ese escenario la salida por eventos es del orden de **~100× más rápida** y ocupa ~440× menos, con tiempos de spike idénticos a los del CSV completo (verificado por comparación). La variabilidad entre corridas es alta en el modo completo (trabaja contra el tamaño de página/fsync del sistema); el modo `--spikes` es estable en ~14–16 ms porque el coste pasa a ser el cómputo del kernel (~14 ns/paso ya medidos antes).

### Experimento descartado: `setvbuf` con buffer de 1 MB

Se probó en una copia en `/tmp` añadir `setvbuf(out, NULL, _IOFBF, 1<<20)` a la salida completa. Con muchos spikes (mediana de 3): completo 1.691 s → 1.397 s y spikes 0.055 s → 0.050 s: ganancia pequeña y dentro del ruido, a cambio de cambiar la semántica de buffering. **No se aplicó.** La optimización efectiva es no escribir la traza completa; el modo completo se mantiene tal cual para cuando se necesita el voltaje paso a paso.

## 6. Cómo se usa

```bash
make test   # incluye los tests nuevos de --spikes
make demo   # modo completo, como hasta ahora

# Salidas por eventos (recomendado para simulaciones largas)
./build/soma_sim lif --i-ext 250 --duration 100000 --dt 0.1 --spikes --out spikes.csv
./build/soma_sim izh --i-ext 10 --duration 200 --spikes --out spikes.csv
./build/soma_sim two --kind basic  --delay 5 --spikes --out spikes.csv
./build/soma_sim two --kind chemical --delay 5 --spikes --out spikes.csv
```

## 7. Estado y pendientes

- `make test` y `make demo` verdes desde `make clean`.
- Sin commitear al momento de documentar (cambios en `src/runtime/sim.h`, `src/runtime/sim.c`, `src/runtime/main.c`, `tests/test_synapse.c`/`tests/test_cli.sh` de esta sesión; el arreglo del doble conteo está en `sim.c`).
- **Pendiente conocido (no parte de este trabajo):** el frontend Python (`soma run <archivo.soma>`) sigue con bugs de ámbito en el código C generado. De momento la vía funcional completa es la CLI `soma_sim`.
- El modo completo sigue siendo lento por diseño (una fila por paso); para trazados largos debe usarse `--spikes`.

