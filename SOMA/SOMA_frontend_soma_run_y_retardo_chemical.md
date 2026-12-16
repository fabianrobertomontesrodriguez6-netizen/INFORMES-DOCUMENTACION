# Soma — Frontend `soma run` end-to-end y retardo chemical real

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_modo_spikes_tests_y_optimizacion.md` (misma carpeta)

Trabajo realizado en tres pasos, en este orden: **(1)** commit de seguridad del estado previo, **(2)** frontend Python `soma run <archivo.soma>` funcionando end-to-end, **(3)** retardo real en la sinapsis química. Cada paso se verificó con tests antes de seguir.

---

## Paso 1 — Commit de seguridad

Commit `d157bed` («Soma: foto previa (runtime C, CLI --spikes, frontend parcial)») con el estado de las sesiones anteriores: runtime C, modo `--spikes`, tests verdes, parser a medio arreglar, ejemplos `.soma` sin trackear y borrador de paper. Solo se incluyeron ficheros del proyecto (sin CSV generados).

## Paso 2 — Frontend `soma run` end-to-end

### Diagnóstico (bugs reales encontrados, no supuestos)

| # | Fichero | Bug | Síntoma |
|---|---|---|---|
| 1 | `lexer.py` | `NUMBER` sin signo: `-70` tokenizaba como `70.0` | Umbrales y reposos **positivos** en el AST y en el C generado |
| 2 | `lexer.py` | `KEYWORD`/`UNIT` sin límite de palabra: `synapses` → `synapse`+`s`, `neuron1` → `neuron`+`1` | La red del ejemplo 5 hacía fallar el parser |
| 3 | `parser.py` | `synapse`/`network` no se consumían antes de delegar | `synapse {}` devolvía placeholders sin consumir (bucle) o error |
| 4 | `parser.py` | `synapse basic {}` no reconocía el tipo | Siempre basic por defecto |
| 5 | `parser.py` | Parámetros IDENT con valor (`a: 0.02`, `c: -65`) se guardaban como `True` | Izhikevich inútil |
| 6 | `parser.py` | `_parse_launch` leía defaults (100/0.1) sin consumir el bloque | “Funcionaba” solo cuando el ejemplo coincidía con los defaults; el ejemplo Izhikevich pedía 200 ms y corría 100 |
| 7 | `parser.py` | Todas las neuronas se llamaban `neuron` | Colisión en el par |
| 8 | `codegen_c.py:139` | `_c_double(SIM_DT)` dentro de un f-string | `NameError: name 'SIM_DT' is not defined` (el error visible al ejecutar `soma run`) |
| 9 | `codegen_c.py` | `LIF_init` (el runtime exporta `lif_init`), llamadas a nivel de fichero fuera de cualquier función, CSV abierto dentro del bucle, `k` usado fuera de ámbito | El C generado no compilaba por cuatro motivos a la vez |
| 10 | `__main__.py` | Compilaba solo el fichero generado, sin enlazar el runtime; no comprobaba el código de salida | `No such file or directory: '/tmp/soma_sim'` enmascarando el fallo real |

### Arreglos

- **Lexer:** `NUMBER` admite signo (`-?\d+\.?\d*`); `\b` al final de `KEYWORD` y `UNIT`. La flecha `->` sigue tokenizando como `ARROW` (el patrón numérico exige dígito tras `-`).
- **Parser:** consume los keywords `synapse`/`network` antes de delegar; tipo de sinapsis explícito (`basic`/`chemical`); parámetros IDENT numéricos con lookahead de `:`; tipo de neurona explícito manda sobre la heurística; nombres únicos `neuron0`, `neuron1`, …; `_parse_launch` lee el bloque de verdad (acepta `duration 100`, `duration: 100` y la forma posicional heredada).
- **Codegen reescrito** (`src/soma/codegen_c.py`): genera un `main()` que llama a la API del runtime ya probada (`sim_run_lif`, `sim_run_izh`, `sim_run_pair`) en vez de duplicar bucles de integración:
  - 1 neurona LIF/Izhikevich sin sinapsis → `sim_run_lif`/`sim_run_izh` con sus parámetros.
  - 2 neuronas LIF + 1 sinapsis → `PairConfig` + `sim_run_pair`.limitación conocida: `sim_run_pair` usa los parámetros LIF por defecto del runtime; del `.soma` salen los `i_ext` y los parámetros de la sinapsis, igual que en la CLI `two`.
  - `network` u otras formas → `ValueError` claro (“las networks aun no estan soportadas…”), sin generar código inválido ni colgar.
- **`__main__.py` reescrito:** resuelve rutas relativas al repo (nada de rutas absolutas grabadas), compila enlazando `neuron.c`/`synapse.c`/`sim.c`, muestra el error de compilación si lo hay, propaga el código de salida del programa generado, y el comando `check` ahora sí parsee y resume el programa.

### Tests del frontend (`tests/test_frontend.py`, 17 tests, en `make test`)

- Lexer: signos en negativos, `->` intacto, prefijos de keyword como IDENT, unidades pegadas a números.
- Parser: signos en `neuron_example`, parámetros Izhikevich y launch 200/0.1 reales, par basic/chemical con sus parámetros, red del ejemplo 5 parsea.
- End-to-end (`soma run` compilando y ejecutando de verdad): ejemplo LIF (4 spikes, primero a 18.3 ms), Izhikevich (5 spikes), par basic (pre 18.4 → post 23.4), `check`, fichero inexistente (rc=1) y red rechazada con mensaje claro (rc=1).
- **Un fallo apareció en esta fase:** comillas anidadas en el mensaje de error del C generado (`"no se pudo abrir "run.csv" …"`), cazado al compilar por primera vez; corregido usando `%s`.

Nota sobre `examples/neuron_example.soma`: con los signos correctos se ve que su `r_m: 10MOhm` + `i_ext: 250pA` da un drive de 2.5 mV y **nunca alcanza el umbral (0 spikes)**. Es el ejemplo original; corre end-to-end (1002 filas) pero no dispara. El ejemplo que dispara es `example1_neuron.soma` (`r_m: 100MOhm`, 4 spikes).

## Paso 3 — Retardo real en la sinapsis química

### Diagnóstico

`chemical_init` guardaba `delay`, pero ningún código lo usaba: el bucle del par chemical llamaba a `chemical_activate()` inmediatamente tras el spike pre. Resultado medido: con `delay=5`, el post disparaba a **+0.8 ms**. Además, `chemical_activate` solo sumaba a `g` (nunca a `g_rise`), así que la conductancia saltaba instantáneamente al máximo y decaía con `tau_decay`: no había forma de subida, solo decaimiento — y cada activación acumulaba sobre ese nivel (con conductancia 1000 el post llegó a 550 spikes en 100 ms).

### Implementación

- **`synapse.h/.c`:** cola de retardo en `ChemicalSynapse` (`pending_delivery_time`, `pending_count`, `pending_scheduled`) espejo de la sinapsis basic, con `chemical_schedule(s, t_pre)` y `chemical_deliver(s, t_now)` (devuelve cuántas activaciones entregó). Al vencer, entrega una activación por spike pendiente.
- **Cinética corregida:** `chemical_activate` vuelve a sumar a `g` **y** a `g_rise`. Como ambas decaen con taus distintos, `g − g_rise` vale 0 al activar, sube hasta el pico (normalizado a `conductance` en `chemical_conductance_ns`) y decae: la doble exponencial AMPA prevista en el diseño.
- **`sim.c` (rama chemical):** cada paso ahora hace decay → `chemical_deliver` → integrar → registrar spikes → `chemical_schedule` si hubo spike pre. Con `delay=0` la entrega ocurre en el paso siguiente (resolución `dt`), igual que cualquier retardo.

### Tests

- **Nuevo `test_chemical_delay_queue` (C):** nada se entrega antes del retardo ni genera conductancia; al vencer activa una vez (conductancia aún 0 por ser el inicio de la subida); tras decaer ~`t_peak` la conductancia llega al pico nominal (1000 nS ± 5); dos spikes programados se acumulan y se entregan juntos.
- **`test_chemical_conductance_accumulation` actualizado** a la semántica correcta (0 tras activar; > 0 tras decaer).
- **`test_pair_chemical_delayed` restaurado:** exige `post_first_spike ≥ pre_first_spike + delay·0.9` (antes solo `≥ 0`).
- **CLI:** el par chemical vuelve a exigir `post − pre ≥ 4.999` (estaba degradado a `≥0.5` por el bug); sumas `--spikes` actualizadas a `4,18` (deterministas con estos parámetros).
- **Frontend:** `test_run_example4_chemical_pair_delay` ya exigía el retardo desde el Paso 2 y era el único rojo de la suite (18.4 < 22.8); tras este paso pasa.

### Mediciones (param por defecto CLI: conductance 50, tau_rise 0.5, tau_decay 5, delay 5)

| Caso | Antes (sin retardo) | Ahora |
|---|---|---|
| chemical, delay=5 | post a +0.8 ms, 20 spikes | **post a +6.3 ms, 18 spikes** |
| chemical, delay=0 | — | post a +1.4 ms (solo el tiempo de subida) |
| chemical, delay=50 | — | post a +50.6 ms |
| `soma run example4` (conductance 1000, tau_decay 10) | post a +0.1 ms, 550 spikes | **post a +5.2 ms, 520 spikes** — idéntico a la CLI con los mismos parámetros (equivalencia verificada); 1000 nS satura el post, por eso el ejemplo se pasó a 50 nS |

El ejemplo 4 cambió `conductance: 1000nS` → `50nS` (el valor por defecto chemical del runtime): con la cinética correcta, 1000 nS mantiene al post por encima del umbral durante milisegundos por pulso; con 50 nS y su `tau_decay: 10ms` el ejemplo muestra el comportamiento limpio (pre 4, post 32, primer post a +6.4 ms).

## Verificación final

- `make clean && make test` — verde: `test_neuron`, `test_synapse` (con los tests nuevos), `test_cli.sh` reforzado y `test_frontend.py` (17 tests, en el `Makefile`).
- `make demo` — OK (chemical ahora: pre 4, post 18, primer post 24.6 ms).
- ASan/UBSan limpios sobre tests C y escenarios CLI chemical.
- Equivalencia `soma run` ↔ CLI comprobada en el par (mismos conteos y primeros spikes).

## Pendiente (no incluido en este trabajo)

1. **STDP cableado:** `chemical_stdp()` sigue sin ninguna llamada; el bucle chemical aún no actualiza el peso `w`. Es el paso 4 de la lista anterior.
2. **Capa network (M5):** `network` parsea, pero el codegen lo rechaza hasta que exista la simulación de red; benchmark de 1000 neuronas + STDP sin hacer en el repo.
3. **Parámetros LIF por neurona en modo par:** `sim_run_pair` usa defaults del runtime (ver limitación en Paso 2).
