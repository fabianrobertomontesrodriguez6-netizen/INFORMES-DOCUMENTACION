# Soma — Alineación de la TESIS con lo implementado y pendientes cerrados

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Origen:** revisión por puntos (veracidad de los informes, TESIS vs. repo,
pendientes técnicos, ubicación del repositorio git). Se verificó cada
afirmación contra el repo antes de tocar nada.

## 1. «Todo verde en make test» — qué era cierto y qué no

Los informes de sesiones anteriores afirmaban suites verdes en momentos en
que el frontend ni compilaba (`soma run` moría en el codegen). Esas
afirmaciones eran prematuras. Estado actual, reproducido hoy desde limpio:

```
make clean && make test    # rc=0
test_neuron: todos los tests pasaron
test_synapse: todos los tests pasaron
CLI OK ... (incl. red, balance, inhibidor)
Ran 18 tests ... OK        (frontend Python, en el Makefile)
```

Queda como regla en este proyecto: ningún informe afirma «verde» sin la
salida de `make test` recién ejecutada incluida junto a la afirmación.

## 2. TESIS.md alineada con lo implementado

La tesis es un anteproyecto (diseño completo, resultados «esperados»), pero
su ficha y su §5 describían la VM de bytecode y el sustrato SQL en el mismo
tono que el motor neuronal, sin separar lo construido de lo diseñado.
Cambios aplicados a `TESIS.md` (sin reescribirla):

- **Ficha del proyecto:** la implementación de referencia pasa a ser
  «frontend Python → C + runtime C11 (`soma_sim`)», y la VM de bytecode y
  la memoria SQL quedan marcadas como diseño (§4.7/§5), no implementadas.
- **Nueva §5.9 «Estado de implementación»**: qué existe y está verificado
  (frontend→C end-to-end, runtime LIF/Izhikevich, sinapsis basic/chemical
  con retardo, STDP cableado, red E/I heterogénea, salida por eventos,
  rendimiento medido), qué **no** existe todavía (VM de bytecode,
  SQLite/sqlite-vec, sesiones/transacciones SQL, sandbox por proceso,
  REPL, simulación event-driven y paralelismo), y la correspondencia honesta
  con §5.4 (tick-driven, `double`).
- La hipótesis H3 (tick de 10⁴ neuronas < 1 ms) queda explícitamente
  **sin verificar** en ese tamaño/modo, en vez de darse por cumplida.

`TESIS.docx` se regeneró desde el `.md` con pandoc (sin imágenes en el
documento; algunas fórmulas complejas quedan como texto TeX, igual que en
la generación anterior). El `.docx` previo había desaparecido de la carpeta
durante el día; el original sigue recuperable en el historial de este repo
(commit `61579ea`) si se necesitara.

## 3. Pendientes técnicos cerrados en esta sesión

### 3.1 Parámetros LIF por neurona en par y red

Antes, el par usaba siempre los LIF por defecto del runtime y la red
igualmente: los parámetros de cada neurona en el `.soma` se perdían.

- Nuevo `LIFParams {tau_m, v_rest, v_thresh, v_reset, r_m}` en `sim.h`.
- `PairConfig.pre_params/post_params` y `NetworkConfig.lif_params`,
  inicializados a los valores históricos en `pair_config_default` /
  `network_config_default`, validados (`tau_m, r_m > 0`).
- CLI `two`: `--pre-tau-m`, `--pre-v-rest`, … `--post-r-m` (10 opciones).
  CLI `network`: `--tau-m`, `--v-rest`, `--v-thresh`, `--v-reset`, `--r-m`.
- Codegen: el par vuelca los parámetros de cada neurona del `.soma`; la red
  usa los de la primera declarada como base (con `tau_spread` encima).
- Tests: `tau_m` pre menor dispara antes (efecto medido en el par),
  `tau_m = 0` → −1, umbral −65 vs −55 en red → más spikes.
  Los tests C que construían configs con `memset` se pasaron a
  `*_config_default` + overrides (con `memset` los parámetros quedaban a 0
  y la validación nueva, correctamente, los rechazaba).

### 3.2 Benchmark comparativo contra NumPy (`benchmarks/bench_compare.py`)

Mismo trabajo sin sinapsis (LIF, i=250 pA, dt=0.1, 1 s biológico),
tiempo de CPU del proceso, millones de neuronas-paso/s:

| N | Soma | NumPy |
|---|---|---|
| 1000 | 70.0 M/s | 31.9 M/s |
| 5000 | 71.6 M/s | 110.7 M/s |
| 10000 | 60.2 M/s | 138.7 M/s |

Conteos de spikes idénticos en ambos (45000/225000/450000): es el mismo
cálculo. Salvedades, en el propio script: el tiempo de Soma incluye
generar la conectividad O(N²) aunque p=0, escribir los eventos a fichero
y arrancar el proceso; el de NumPy incluye su bucle Python por paso.
PyTorch no está instalado en esta máquina: el script lo detecta y lo omite
(no se inventan números sin medir).

## 4. El repositorio git de Soma

Soma vivía dentro del único repo Git de la home (`/home/rocko`), por eso
`git status` listaba archivos de todo el home y los commits había que
acotarlos por rutas. **Solución aplicada:** Soma ahora tiene su propio
`.git` (repo anidado, como ya ocurría con `Documentos/`):

- `git -C Soma status` ya solo lista ficheros de Soma; el historial de
  sesiones anteriores queda en el repo de la home (commits `818edc4`,
  `d157bed`, `9ec2865`, `3f0befe`, `4d42d11`, `b3afbf1`, `20e8e8f`).
- Este repo (`INFORMES-DOCUMENTACION`, rama `documentacion-soma`) no cambia.
- Revertir sería borrar `Soma/.git`; no se ha creado remoto para el código
  de Soma (sigue sin publicar fuera de la máquina, salvo la documentación).

## Estado resultante

- `make test` verde verificado (con la salida recién ejecutada arriba).
- TESIS alineada: propuesta (§4.7/§5) vs. construido (§5.9), sin tocar el
  resto del anteproyecto.
- Pendientes de la revisión cerrados: parámetros por neurona y comparativa
  NumPy. PyTorch queda a falta de instalarlo en la máquina.
