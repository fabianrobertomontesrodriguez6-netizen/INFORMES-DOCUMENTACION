# Soma — Régimen cortical (ruido + adaptación), PyTorch, tick H3 y VM/SQL mínimo

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_regimen_balanceado.md`

Cierra los cuatro pendientes que quedaban tras el régimen balanceado.

## 1. Régimen cortical 1–20 Hz con CV ~1: ruido + adaptación

**Mecanismo nuevo en `sim_run_network`:**

- `noise_sigma_pa` (defecto 0): ruido gaussiano por neurona y paso,
  generado con Box-Muller desde un RNG propio por semilla (determinista:
  misma semilla ⇒ salida byte a byte idéntica, verificado).
- `adapt_step_pa` / `adapt_tau_ms` (defectos 0 / 100): adaptación activada
  por spike — cada spike suma `adapt_step` a una corriente sustractiva que
  decae con `adapt_tau`. Es el feedback negativo que estabiliza tasas.
- CLI: `--noise-sigma`, `--adapt-step`, `--adapt-tau`. Frontend: los tres
  parámetros propagados desde la `synapse` del `.soma`.

**Exploración** (todo con la heterogeneidad e inhibición rápida del trabajo
anterior; N=1000 salvo nota): sin ruido/adaptación el sistema saltaba de
tónico regular (CV~0.15, ~50 Hz) a avalancha (>200 Hz) con una transición
muy nítida. Con ruido+adaptación aparece una zona intermedia habitable:

| Configuración (500 ms biológicos) | Tasa | CV-ISI | Sync |
|---|---|---|---|
| Solo ruido (σ=150) sobre el preset anterior | 86.8 Hz | 0.89 | 3.2 |
| Solo adaptación (20 pA, τ=100) | 14.9 Hz | 1.18 | 5.2 |
| **Preset cortical (σ=150, adapt. 25 pA/τ80)** | **17.3 Hz** | **1.03** | **3.4** |
| Preset a 1000 ms | **13.9 Hz** | **0.82** | **4.2** |

El preset cortical fijado es: `i-ext=115` heterogéneo, conductance 1.5,
inh 0.2/4.5 nS, `noise-sigma=150`, `adapt-step=25`, `adapt-tau=80`,
driven-frac=1.0. A 1 s biológico: **13.9 Hz, CV 0.82, 962/1000 activas** —
dentro de la banda cortical pedida (1–20 Hz, CV~1), con la salvedad honesta
de que la sincronía por bins de 1 ms (4.2) sigue siendo mayor que en una
corteza real y de que las tasas dependen de seguir cerca del punto de
operación calibrado (transición de fase, no meseta ancha). `make bench`
incluye este escenario con sus métricas.

Tests: determinismo del ruido (dos corridas idénticas), adaptación fuerte
suprime la tasa tónica (200→<200 spikes en la config de control),
σ negativa → −1.

## 2. PyTorch instalado y comparativa completa

Instalado **torch 2.15.0+cpu** en user-site (`pip install --user
--break-system-packages --index-url .../whl/cpu torch`; la primera
instalación sin el flag falló por PEP 668). `bench_compare.py` ahora mide
los tres (mismo trabajo: LIF sin sinapsis, 10⁴ pasos):

| N | Soma | NumPy | PyTorch |
|---|---|---|---|
| 1000 | 80.4 M/s | 33.8 M/s | 11.9 M/s |
| 5000 | 71.0 M/s | 106.3 M/s | 35.5 M/s |
| 10000 | 59.1 M/s | 146.4 M/s | 48.9 M/s |

(millones de neuronas-paso/s de CPU; conteos de spikes idénticos en los
tres). Soma gana a N=1000 y a PyTorch en todos los tamaños; NumPy gana
desde N=5000 por vectorización — incluyendo en el tiempo de Soma la
generación O(N²) y la salida a fichero. PyTorch paga overhead de op por
paso en vectores pequeños; un uso por chunks cambiaría la foto y no se
midió.

## 3. H3 medida (tick): cumple sin sinapsis, no con 10⁵

`benchmarks/bench_tick.py`, N=10000, CPU por tick (incluye generación y
salida, cota superior):

| Configuración | ms/tick | vs <1 ms |
|---|---|---|
| p=0 (sin sinapsis) | **0.163** | ✅ cumple |
| p=0.001 esparso (~100k sinapsis) | 1.5 | ❌ no cumple |
| p=0.001 régimen por defecto | 21.9 | ❌ tormenta + salida |

La TESIS (§5.9) queda actualizada con este veredicto: el kernel de
neuronas sí entra en el presupuesto; el tick completo con sinapsis no, que
es exactamente el hueco que el diseño event-driven de §5.4 pretendía
cubrir. La otra mitad de H3 (recuperación SQL p95) sigue sin medirse a
escala: la capa SQL completa no existe (ver punto 4).

## 4. VM de bytecode + sustrato SQL: corte mínimo funcional

Primer corte real de la arquitectura de la TESIS (§4.7/§5.2), sin
pretender el diseño completo:

- **`src/runtime/vm.c/.h`**: VM de pila en C. Opcodes del subconjunto:
  `PUSH_CONST`, `POP`, aritmética (`ADD/SUB/MUL/DIV`, con error por
  división por cero), `NEW_NEURON`, `EXCITE`, `TICK` (dt=0.1 ms),
  `SPIKES`, `PRINT`, `HALT`, y memoria: `MEM_STORE`/`MEM_RECALL`.
  Errores tipados por mensaje (`vm_error`), sin crashes ante underflow.
- **Persistencia SQL real**: tabla `engrams(text, score)` en SQLite.
  `MEM_STORE` inserta (texto, score); `MEM_RECALL "txt"` devuelve el score
  del engrama más reciente que contiene el texto, o −1. Verificado entre
  sesiones: guardar, cerrar, reabrir la misma DB en otra VM y recuperar.
- **Ensamblador de texto** (`vm_load_text`): una instrucción por línea,
  `OP número` / `OP "texto"`, comentarios `#`. Es el formato fuente del
  prototipo (`examples/vm_demo.txt`); compilar `.soma` → bytecode es
  trabajo futuro declarado.
- **CLI:** `soma_sim vm programa.txt [db]` imprime por `PRINT`.
- **Enlace SQLite:** esta máquina no tiene el paquete `-dev` (solo la
  librería runtime), así que `vm.c` declara la API mínima y el Makefile
  enlaza `-l:libsqlite3.so.0`. Con `libsqlite3-dev` basta `-lsqlite3`.
- **Tests** (`tests/test_vm.c`, en `make test`): aritmética, errores
  (underflow, ÷0, opcode desconocido), neurona VM con 4 spikes en 1000
  ticks, persistencia entre VMs. Demo CLI en `test_cli.sh`.

**Limitaciones explícitas del corte:** las neuronas de la VM no tienen
sinapsis todavía (sin `NEW_SYNAPSE`/`TICK` con red), no hay control de
flujo ni colecciones, el esquema SQL es mínimo (3 columnas frente al
Apéndice B de la TESIS), sin sesiones/transacciones, sin embeddings ni
búsqueda vectorial, y sin sandbox. Es la prueba de que el camino
VM+SQL funciona y persiste — el diseño completo sigue en la TESIS.

## Verificación

`make test` verde desde limpio: `test_neuron`, `test_synapse`,
**`test_vm`** (nuevo objetivo en el Makefile), CLI y 23 tests de frontend.
ASan/UBSan limpios en la suite C.

## Actualización: VM v2 y preset cortical fijado

**Régimen cortical.** El preset con ruido+adaptación quedó fijado y medido
también a 1000 ms: **13.9 Hz, CV-ISI 0.82, sync 4.2, 962/1000 activas**,
determinista byte a byte. `make bench` lo incluye como escenario
balanceado con métricas (0.80 s de CPU por 500 ms biológicos en la
corrida de referencia).

**VM v2** (esta misma sesión, tras redactar el informe):

- Sinapsis entre neuronas VM: `NEW_SYNAPSE` y `NEW_SYNAPSE_TAUS`
  (conductancia, retardo y taus AMPA por sinapsis; factores de
  decaimiento y pico precomputados por sinapsis). `TICK` procesa
  decay → entrega con retardo → corrientes → spikes → STDP pairwise →
  schedule, espejo del par chemical de `sim.c`. La demo
  `examples/vm_synapse_demo.txt` produce 20 spikes post, idéntico al par.
- Control de flujo: `DUP`, `SWAP`, `JUMP`, `JUMP_IF_FALSE` (destinos por
  índice de instrucción, validados), con bucle de cuenta atrás en tests.
- **Compilador `.soma` → VM** (`src/soma/vm_codegen.py`, comando
  `soma vmrun`): soporta una neurona LIF por defecto, par con sinapsis
  chemical y networks pequeñas (≤64, replicando la generación por
  semilla de la vía C: mismos conteos por neurona). Rechaza con
  mensaje claro lo que el corte VM aún no expresa: Izhikevich, sinapsis
  basic y parámetros LIF no por defecto. Ejemplo verificado: `vmrun`
  sobre el ejemplo 1 imprime `4` (spikes), igual que la vía C.
- Tests: `test_vm` ampliado (flujo, sinapsis), 5 tests nuevos de frontend
  (23 en total), ASan/UBSan limpios en toda la suite C.

## Actualización M3: olvido, consolidación y scripts sandboxeados

- **Olvido** (`MEM_FORGET`): borra engramas con score < umbral (de la
  pila), devuelve el conteo y audita en la tabla `consolidations`.
- **Consolidación** (`MEM_CONSOLIDATE`): fusiona textos duplicados
  exactos conservando el más reciente, devuelve cuántos eliminó y audita.
  Fijado en tests (tres filas «gato negro» → 2 fusionados, score 0.7).
- **Scripts de la BD en sandbox por proceso:** tabla `scripts` (nombre
  único, cuerpo), `vm_script_save` con upsert, y
  `vm_run_script_sandboxed`: el padre lee el cuerpo, lo escribe a un
  temporal y hace fork+exec del propio `soma_sim` (resuelto como hermano
  o `$SOMA_SIM_BIN` si el llamante no es `soma_sim` — sin eso, llamarlo
  desde un test se re-ejecutaba en bucle, fallo real cazado en esta
  sesión) con `RLIMIT_CPU`/`RLIMIT_AS` (omitido solo en builds ASan, que
  necesitan su shadow de ~14 TB virtuales), timeout con `SIGKILL` y la
  BD abierta **en solo lectura** en el hijo (capacidad `db:read` de
  §4.9: un `MEM_STORE` desde el script recuperado falla, verificado).
  Un bucle infinito (`JUMP 0`) muere por timeout en ~1 s sin colgar.
  CLI: `script-save DB NOMBRE FICHERO` y `script-run DB NOMBRE [TIMEOUT]`.

## Puente .soma→VM (pasos 1–4) y snapshot/sesiones

Tras el corte M3 se ejecutó el puente entre mundos en el orden propuesto:

1. **Primitivas de cuerpo en `.soma`** — el parser acepta sentencias tras
   las declaraciones (`pensar`, `excitar`, `spikes`, `recordar` con
   `saliencia`, `recuperar` con `limite`, `olvidar <id>`, `consolidar`,
   `guardar`/`cargar`, `abrir_sesion`/`cerrar_sesion`,
   `en_transaccion { ... }`) y el compilador VM las emite como opcodes
   (`TICK`, `MEM_*`, `SNAPSHOT_*`, `SESSION_*`, `TX_*`). Si hay cuerpo,
   sustituye al tick implícito del codegen (la demo
   `examples/vm_body_demo.soma` imprime `4` spikes y `0.9` recuperado).
2. **Persistencia del cuerpo** — `SNAPSHOT_SAVE/LOAD` guardan neuronas
   (parámetros, v, i_ext, conteos) y sinapsis (incl. `w`, `g`, `g_rise`)
   en tablas snapshot por nombre de cuerpo; cargar sustituye la red
   (las activaciones pendientes no se persisten en este corte).
3. **Sesiones/transacciones** — `SESSION_OPEN` crea fila con versión
   creciente por cuerpo; `TX_BEGIN/COMMIT/ROLLBACK` usan transacciones
   SQLite reales (rollback verificado: lo guardado dentro se pierde) y
   `TX_COMMIT` incrementa la versión de sesión; cerrar con tx abierta
   hace rollback. `MEM_RECALL` con `limite` usa `MEM_LIST` (imprime
   scores recientes y empuja el conteo).
4. **Scripts desde el lenguaje** — ya cableado vía CLI/sandbox en M3;
   versionado/hash y capacidades granulares quedan fuera (ver pendiente).

## Actualización VM v2 + barrido de robustez cortical

**VM completa en lo ejecutable:** `NEW_NEURON_PARAMS` (LIF con los 5
parámetros), `NEW_NEURON_IZH` (v0,a,b,c,d,i_ext), `NEW_SYNAPSE_BASIC`
(pulso de un paso, sin STDP), `MEM_LINK` (enlaces entre engramas),
`RUN_SCRIPT` (ejecuta el script guardado en sandbox desde la propia VM,
imprime su salida capturada y empuja el rc). El snapshot persiste tipo
de neurona y estado Izhikevich, y sinapsis basic/chemical con su estado
STDP. Scripts **versionados con hash** FNV-1a (tabla `script_versions`,
`vm_script_version`, CLI imprime la versión al guardar). Tablas nuevas:
`brains`, `recalls` (log de cada recuperación con procedencia),
`engram_links`, `script_versions`; sesiones ya existían de la sección
anterior. El compilador `.soma`→VM ya no rechaza parámetros no-default,
Izhikevich ni basic: `vmrun` sobre los ejemplos 1/2/3 reproduce los
conteos de la vía C (4 / 5 / 4+4 spikes). Tests C nuevos
(`test_vm_v2_ops`) y 26 de frontend en verde; ASan limpio.

**Barrido de robustez del preset cortical** (N=1000, 500 ms, resto del
preset fijo; tasa/CV/sync medidos sobre el CSV de spikes):

| i-ext | adapt. 25/80 | adapt. 60/150 |
|---|---|---|
| 90 | 0.3 Hz (colapso) | 0.2 Hz |
| 115 | 17.3 Hz, CV 1.03 | 3.6 Hz, CV 0.72 |
| 140 | 34.0 Hz, CV 1.09 | 7.5 Hz, CV 0.84 |

Lectura honesta: por debajo de ~105 pA la actividad se apaga en ambos
casos (transición de fase, no meseta ancha); por encima, el CV≈1 se
mantiene y la tasa escala con el drive. La adaptación fuerte desplaza
las tasas a la banda baja (3.6–7.5 Hz) sin ensanchar el umbral de
activación. Ensanchar la ventana de verdad requeriría ruido temporal
correlado o adaptación homeostática lenta activa sobre la tasa — fuera
de este corte, documentado como pendiente.

## Actualización memoria híbrida + bloqueo optimista

- **Embeddings por hashing** (64 dims, tokens con signo por FNV-1a,
  normalizados) almacenados por engrama en `engram_vectors` desde
  `MEM_STORE`, con backfill al abrir DBs antiguas. No son embeddings
  semánticos de lenguaje: son el vectorizador determinista del prototipo.
- **`MEM_RECALL_HYBRID "txt" k`** — score = 0.7·(cos+1)/2 + 0.3·hit
  textual, orden descendente, imprime los top-k y loguea cada
  recuperación en `recalls`. En la demo (`vm_hybrid_demo.txt`):
  «gato» puntúa 0.897 frente a 0.35 de «perro blanco» a igual saliencia.
- **`MEM_REPLAY`** — refuerza +0.05 por recuperación registrada
  (tope 1.0) los engramas presentes en el log y audita en
  `consolidations.replayed`. Es la consolidación por replay en su forma
  mínima: promueve lo recuperado, no muestrea episodios ni fusiona
  representaciones (§5.5 completo).
- **Bloqueo optimista multi-proceso:** la versión del cerebro vive en
  `brains`; `SESSION_OPEN` la lee y `TX_COMMIT` solo progresa si sigue
  igual (`UPDATE ... WHERE version=?`), en caso contrario rollback +
  error «conflicto de version optimista». Verificado con dos VMs
  intercaladas sobre la misma DB en `test_vm.c`.
- **Lenguaje:** `recuperar_hibrido "txt" limite = k` y `replay` como
  sentencias de cuerpo compilables a VM (tests de parser/codegen).

## Pendiente tras esto

- VM/memoria: esquema SQL completo del Apéndice B (capas y demás tablas
  con semántica propia, procedimientos), embeddings semánticos reales
  con búsqueda indexada (hoy: bruta sobre vectores de hashing),
  consolidación por replay de episodios con muestreo (§5.5), y
  procedencia completa de scripts (hash padre, autor) más allá de
  versión/hash actuales.
- Régimen cortical a tasas bajas sostenidas lejos del punto crítico
  (aquí dependemos de estar cerca de la transición; ruido+adaptación
  amplían la ventana, no la hacen infinita).
- H3 con sinapsis: event-driven (§5.4) o aceptar 1.5 ms/tick como coste
  del tick-driven a 10⁵ sinapsis.
