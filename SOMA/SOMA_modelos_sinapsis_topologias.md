# Soma — Modelos, sinapsis, plasticidad, topologías, launch y entregables

**Proyecto:** Soma — https://github.com/fabianrobertomontesrodriguez6-netizen/SOMA
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_regimen_cortical_VM_SQL.md`

Este informe cubre la pulida de la revisión por bloques (modelos/biología,
launch/backends/unidades, memoria, H3/régimen cortical y entregables de la
Fase 5) y deja constancia de lo implementado, lo medido y lo diferido con
motivo. Nada de lo diferido quedó sin declarar.

## 1. Modelos de neurona nuevos

| Modelo | Dónde | Notas |
|---|---|---|
| **AdEx** | `neuron.c` (`adex_*`), CLI `adex`, vía C `.soma` | Brette & Gerstner: término exponencial + adaptación `w` (a=2 nS, b=60 pA, τw=30 ms por defecto). Con b=0 dispara 3 veces/100 ms; con b=60, 2 (adaptación visible). |
| **Hodgkin-Huxley** | `hh_*`, CLI `hh`, vía C | Constantes clásicas (120/36/0.3 mS/cm²), subpasos internos ≤0.025 ms, `i_ext` en µA/cm² (desviación de unidades documentada en `neuron.h`). Reposo estable en −65 mV (0 spikes sin corriente); con 10 µA/cm²: 4 spikes/200 ms. |
| **Bicompartimental** | `multi2_*`, CLI `multi`, vía C | Soma+dendrita LIF con acoplamiento `g_c`. Entrada somática 250 pA → 2 spikes/100 ms; la misma por dendrita → 0 (atenuación real del acoplamiento). |

En la VM, AdEx/HH/Multi **no** existen todavía: el compilador VM los rechaza
con mensaje claro (la VM cubre LIF por defecto/con parámetros e Izhikevich).

## 2. Sinapsis nuevas

- **NMDA** (par, red y VM): bloqueo Mg²⁺ dependiente de voltaje
  `B(V)=1/(1+exp(−0.062·V)/3.57)` dentro de `chemical_current_pa_peak`;
  taus por defecto 50/100 ms (pico post a +41 ms en el par de prueba).
- **GABA-A / GABA-B**: presets chemical (reversals −80/−90 mV; GABA-B
  lento 50/100 ms) aplicados cuando el llamante no fija reversal/taus.
  El par GABA-A deja al post en 0 spikes (test CLI).
- **Eléctrica (gap junction)**: corriente instantánea bidireccional
  `g·(v_pre−v_post)` con voltajes de inicio de paso, en par, red y VM
  (`NEW_SYNAPSE_GAP`). Sin retardo ni STDP, declarado.
- **Dopamina**: factor multiplicador del STDP pairwise
  (`chemical_stdp_scaled`, `--dopamine` en CLI, parámetro `dopamine` en
  `.soma`, `SET_DOPAMINE` en VM).

## 3. Plasticidad ampliada

- **Triplet STDP** (simplificado): trazas `r_pre/r_post/r_post2` con
  decaimientos separados; la ráfaga postsináptica amplifica vía el
  término lento (propiedad que distingue al triplet del pairwise).
  Modos por config: `pairwise|triplet|bcm` (`--plasticity`).
- **BCM**: actividad post filtrada (τ=20 ms) y umbral deslizante
  `theta` (τ=1000 ms) por neurona; `Δw ∝ r_pre·act·(act−theta)`.
- **Homeostasis intrínseca** (red): umbral por neurona ajustado por el
  error entre tasa estimada (EMA) y objetivo (`--homeo-target`).
- **Poda estructural**: cada N pasos se desactivan sinapsis chemical con
  `w` bajo el umbral configurado (`--prune-period`). Las **altas** de
  sinapsis nuevas quedan diferidas: exigen reconstruir la adyacencia CSR.
- Corregido el comentario engañoso «STDP triplet fields» de `synapse.h`
  (los campos eran pairwise; ahora las trazas triplet son explícitas).

## 4. Topologías de red

`--topology random|spatial|smallworld|scalefree|layered` (+`--topo-param`):
aleatoria (comportamiento histórico intacto, mismos conteos por semilla),
espacial en anillo (gaussiana de distancia, mismo sorteo por par),
mundo pequeño (anillo k-vecinos + recableado β), libre de escala
(Barabási–Albert con m por defecto 2: N=200 → exactamente 400 aristas) y
por capas (solo capa→siguiente). La generación se refactorizó a lista de
aristas + creación en dos fases, conservando los sorteos por flujo.

## 5. Launch, unidades y solver

- `launch {}` acepta `solver euler|midpoint`, `mode full|spikes`,
  `inject <pA>` (override de `i_ext`) y `record <idx>` (parseado; la vía C
  lo rechaza explícito: monitor de voltaje pendiente).
- La vía C honra `mode spikes` (llamadas `_ex`) e `inject`; `solver` fuera
  de euler/midpoint se rechaza (Izhikevich ya integra con punto medio).
- **Análisis dimensional en compilación**: cada parámetro con unidad debe
  llevar la esperada (`tau_m: 20mV` es error de compilación con línea:col).
- HDF5 no se implementó: no hay libhdf5 en la máquina y el formato de
  eventos CSV es nuestro formato de intercambio documentado.

## 6. Memoria (resto del bloque)

Lo implementado en vueltas anteriores se mantiene (híbrida por hashing,
replay mínimo, optimista entre procesos, scripts versionados). Sigue
pendiente, declarado: esquema completo del Apéndice B con semántica por
tabla (capas, procedimientos, auditoría completa), embeddings semánticos
reales con búsqueda indexada, consolidación por replay de episodios con
muestreo (§5.5), y sandbox con capacidades más allá de `db:read`
(hoy la VM simplemente no tiene opcodes de fichero/red).

## 7. Backends y H3

GPU/Loihi/SpiNNaker siguen siendo fases futuras del plan (§5.4): no hay
hardware ni toolchain en esta máquina, y no se finge lo contrario.
El tick H3 quedó medido en `benchmarks/bench_tick.py`: sin sinapsis
0.163 ms (cumple), con ~10⁵ sinapsis esparso 1.5 ms (no cumple),
tormenta 21.9 ms. El event-driven sigue siendo el camino para cerrarlo
con sinapsis en presupuesto; es una reescritura del kernel, no un parche,
y queda como trabajo futuro con los números que lo justifican.

## 8. Entregables Fase 5

- **Paper PDF**: `paper_soma.pdf` (2 págs., logo en portada, generado con
  pandoc/xelatex desde `paper_soma.md`).
- **Video demo**: `assets/demo.mp4` (~1:48, 9 diapositivas con narración
  ES, gráficos reales de voltaje/raster generados por `soma_sim`;
  reproducible con `benchmarks/make_demo_video.py`).
- **Comparativa Brian2** (`benchmarks/bench_brian2.py`, target numpy):
  validación de neurona única 18.2 ms vs 18.3 ms de Soma (OK) y red
  N=1000 a 8.1M neuronas-paso/s frente a 15.4M de Soma en régimen esparso
  comparable, con simplificaciones declaradas (kick instantáneo en Brian2
  frente a doble exponencial+STDP en Soma).
- **Repo de código publicado**: https://github.com/fabianrobertomontesrodriguez6-netizen/SOMA
  (público, rama `main`). La documentación sigue en este repositorio
  (`INFORMES-DOCUMENTACION`), como biblioteca separada del código.

## 9. Actualización: tests fijados y barrido cortical

La re-verificación independiente detectó que la ola de modelos/sinapsis/
plasticidad/topologías funcionaba pero **no estaba fijada por tests C**.
Queda fijada en `tests/test_synapse.c` y `tests/test_neuron.c`:

- **NMDA:** ratio de corriente con/sin bloqueo Mg²⁺ a −20 mV igual a
  `B(−20)` analítico (tol. 1e-9); par NMDA con pico post a 59.4 ms.
- **GABA/electrical/dopamina (par):** GABA-A (preset del núcleo, reversal
  −80) y GABA-B (−90, lento) dejan el post en 0; electrical con g=5 da
  3 spikes en el lado conducido y 0 en el otro en ambos sentidos (la
  bidireccionalidad se ve como carga: 4→3); dopamina 0 congela `w` en
  0.5 exacto y w crece con el factor (3 > 1 > 0).
- **Triplet/BCM (unidad):** la ráfaga (r_post2=1) potencia exactamente el
  doble que el caso aislado; BCM sube/baja según actividad vs umbral con
  valores cerrados.
- **Topologías:** smallworld (k=4) y scalefree (m=2) dan exactamente 400
  aristas en N=200; spatial y layered recortan frente a la aleatoria.
- **Homeostasis/poda:** con ventana de 2000 ms la homeostasis lleva los
  spikes de 4550 a 3050 (el primer intento con ventana de 200 ms falló
  por diseño del test: el estimador τ=1000 ms aún no había superado el
  objetivo — corregido el test, no el mecanismo); la poda con umbral
  0.6 elimina la recurrencia y reduce el total a igual nº de sinapsis.
- **VM:** opcodes `NEW_SYNAPSE_GAP`/`NEW_SYNAPSE_NMDA_REV` con reversal
  por sinapsis, `SET_DOPAMINE` (STDP escalado en el tick VM) y el
  compilador VM emitiendo los kinds nuevos en par y red.

**Barrido de robustez cortical** (preset con ruido+adaptación, N=1000,
500 ms): con adaptación 25/80 las tasas son 0.3 Hz (i=90, colapso),
17.3 Hz/CV 1.03 (i=115) y 34 Hz/CV 1.09 (i=140); con adaptación fuerte
60/150, 3.6 Hz (i=115) y 7.5 Hz (i=140). Lectura: la transición sigue
siendo nítida por debajo de ~105 pA (sin ventana ancha), pero una vez
activa, el CV≈1 se mantiene en todo el rango y la adaptación fuerte
comprime las tasas a la banda baja 3.6–7.5 Hz.

## 10. Actualización: paridad VM↔C, replay muestreado y procedencia

Ola siguiente de cierre de huecos (pendientes declarados en §5.9):

- **Topologías en VM:** el compilador `.soma`→VM ya no genera siempre
  red aleatoria: replica las cinco topologías de `sim_run_network`
  (mismo orden de sorteo del RNG de conectividad y de heterogeneidad,
  misma lista de aristas). Verificado por test de equivalencia exacta:
  conteos de spikes **por neurona** idénticos entre `soma run` y
  `soma vmrun` en una red por topología. Antes, un programa con
  `topology: spatial` divergía en silencio entre vías.
- **Dinámicas en VM:** opcodes `SET_PLASTICITY` (pairwise/triplet/BCM),
  `SET_HOMEOSTASIS` y `SET_PRUNING`; el tick VM espeja las fases de la
  red C (pre→post en triplet, post→pre en BCM, poda al final del paso).
  Equivalencia exacta también fijada por test (triplet, BCM y
  homeostasis+poda sobre la misma red). De paso se corrigió el codegen
  C, que ignoraba `prune_w_threshold` declarado en `.soma`.
- **Modelos en VM:** AdEx, Hodgkin-Huxley y bicompartimental dejan de
  rechazarse (`NEW_NEURON_ADEX/HH/MULTI2`, snapshot persistente de los
  cinco tipos) y `SET_DT` fija el paso de la VM (antes un `dt ≠ 0.1`
  divergía en silencio; ahora se honra y se testea).
- **Replay muestreado:** `MEM_REPLAY [k]` refuerza una muestra sin
  reemplazo de los engramas del log de recuperaciones, ponderada por
  su nº de recuperaciones; sin límite, el 10% (mínimo 1). Sintaxis
  `replay limite = k` en `.soma`. Fijado: con 20 engramas recuperados,
  `MEM_REPLAY 3` refuerza exactamente 3 a +0.05.
- **Sesiones:** `SESSION_OPEN` falla con conflicto si el cuerpo ya
  tiene una sesión abierta (además del bloqueo optimista al
  commitear, que se mantiene).
- **Procedencia de scripts:** columnas `parent_hash` y `author` en
  `scripts` y `script_versions` (migraciones incluidas). Autor por
  argumento, `$SOMA_AUTHOR` o `unknown`; padre, el hash de la versión
  anterior. Consultable con `soma_sim script-info DB NOMBRE` y fijado
  en tests C y de CLI.

Sigue pendiente, declarado: el esquema SQL completo del Apéndice B con
semántica por tabla, embeddings semánticos reales con búsqueda
indexada, colecciones de §4.7, el monitor `record`, el event-driven
(§5.4) y los backends GPU/Loihi/SpiNNaker. Suite: `make test` verde
con 37 tests de frontend; ASan/UBSan limpios.

## 11. Actualización: esquema del Apéndice B poblado y recuperación indexada

- **Tablas del Apéndice B con semántica:** `schema_migrations`,
  `bodies`, `layers` (una por modelo presente), `neurons`,
  `synapses` (pre/post por FK a `neurons`, invariante I1 verificable
  con JOIN), `plasticity_rules`, `metrics` y `audit_log` append-only.
  Se pueblan desde `vm_snapshot_register()` **dentro de la misma
  transacción** que el snapshot operativo (`snapshot_*` sigue siendo
  lo que se carga; las nuevas son el registro consultable).
  Desviaciones declaradas frente al SQL literal del diseño:
  `brains(name)` en lugar de `brains(id,...)`, marcas temporales REAL
  (ms) en lugar de TEXT, y `engrams` simplificado del prototipo
  (sin `brain_id`/tipo). Consulta de conteos e integridad:
  `vm_registry_info()` en `vm.h`.
- **Auditoría:** `script_save`, `session_open/close`,
  `snapshot_save/load` y consolidaciones escriben en `audit_log`;
  cada snapshot registra 3 métricas en `metrics`.
- **Recuperación en dos etapas (§5.5):** FTS5 (`engrams_fts` con
  triggers de sincronización y backfill) como índice textual
  selectivo (MATCH con prefijos) y, solo si no hay coincidencias, el
  índice invertido `engram_dims` sobre las dimensiones no nulas del
  embedding; el reordenamiento conserva el score
  `0.7·((cos+1)/2) + 0.3·hit`. Sin índices (DB readonly antigua) o sin
  candidatos se cae al barrido completo. Embedding v2: tokens +
  trigramas (peso 0.5), con recomputo versionado (`embed_meta`) al
  abrir DBs de la v1. La demo híbrida ahora devuelve 1 candidato
  (score 0.888) en lugar de 2.
- **Bug corregido de paso:** el flag NMDA no se persistía en el
  snapshot (una sinapsis NMDA recargaba como chemical común); ahora
  hay columna `nmda` con migración y test por consulta directa.
- **Rendimiento de la recuperación:** el backfill inicial sobre
  10⁴ engramas tardaba minutos por venir con ~17 autocommits
  (fsync) por engrama; envuelto en transacción baja a ~1.5 s y el
  `MEM_STORE` individual también va en una transacción
  vector+dims. Benchmark nuevo `benchmarks/bench_recovery.py`:
  10⁴ engramas, consulta selectiva — corrida completa de proceso
  (arranque + apertura + consulta) p50 44–70 ms y p95 59–122 ms
  según la carga de la máquina (dos corridas); la operación pura
  in-process queda por medir, así que el objetivo < 50 ms de §5.7
  no se declara cumplido.

Sigue pendiente, declarado: la forma literal completa del Apéndice B
(`engrams` con tipo/procedencia, sesiones por `brain_id`, etc.),
embeddings semánticos de modelo externo, colecciones de §4.7, monitor
`record`, event-driven y backends de hardware. Suite: `make test`
verde (37 de frontend), ASan/UBSan limpios.

## 12. Actualización: colecciones §4.7 y monitor `record`

- **Colecciones en la VM:** `BUILD_VECTOR n`, `BUILD_DICT p`,
  `INDEX`, `SET_INDEX` (en vector admite `idx == len` como append;
  en dict inserta o actualiza) y `COLLECTION_LEN`. Los ids viajan
  por la pila como doubles (como los índices de neurona); límites
  duros: 64 colecciones × 4096 elementos. Errores estrictos sin
  crash: índice fuera de rango, clave ausente, id inválido.
  Ejemplo: `examples/vm_collections_demo.txt` (salida fijada en CLI:
  30, 99, 4, 200, 1).
- **Resto de §4.7 de bajo nivel:** `MOD`/`NEG`/`POW`, comparaciones
  `EQ`–`GE`, lógica `AND`/`OR`/`NOT` y globales
  `LOAD_GLOBAL`/`STORE_GLOBAL` (error si la variable no existe).
  Quedan fuera, declarados: `CALL`/`RETURN`/`LOOP`, variables
  locales, `READ_LAYER`/`SET_PARAM`, `INPUT`/`ACT`, `NATIVE_CALL` y
  depuración. Las colecciones/globales son estado de ejecución: no
  se persisten en el snapshot.
- **Monitor `record` implementado en ambas vías** (antes: rechazado
  explícito). Semántica fijada: índice de neurona a monitorizar.
  - Vía C: en neurona única y par se escribe la **traza completa**
    (record manda sobre `mode spikes`); en red la salida pasa a ser
    `time_ms,v_mv` de esa neurona **en lugar de** los eventos
    (`NetworkConfig.record_idx`, validado en rango; también
    `soma_sim network --record IDX`).
  - VM: `VOLTAGE` (voltaje actual) y `RECORD_TICK` (cabecera +
    una fila por paso, tras integrar y aplicar el reset de spike).
    El compilador emite `RECORD_TICK` para programas sin cuerpo;
    con cuerpo se rechaza explícito (el ensamblador puede combinar
    `TICK 1` + `VOLTAGE` a mano).
  - Fijado por tests: traza de neurona única idéntica en spikes
    (reset −75.0 a los 18.3 ms en ambas vías) y **traza de red
    byte a byte idéntica** entre `soma run` y `soma vmrun` (1000
    pasos). Diferencia declarada: la traza VM no incluye la fila
    inicial t=0 que sí lleva la traza completa de neurona única
    en la vía C, y en red la vía C tampoco la incluye.

Sigue pendiente, declarado: la forma literal del Apéndice B,
embeddings semánticos externos, el resto de opcodes de §4.7,
event-driven (H3 con sinapsis), régimen cortical robusto, bench a
100k con sinapsis, validación NEURON y backends de hardware. Suite:
`make test` verde (40 de frontend), ASan/UBSan limpios.

## 13. Actualización: resto de opcodes §4.7 (control, locales, red, E/S, nativos)

Con esto, todos los grupos de la tabla §4.7 tienen implementación:

- **Llamadas:** `CALL k`/`RETURN` con pila de frames (máx. 64; la
  recursión descontrolada frena con error, no con stack overflow).
  `LOAD`/`STORE s`: 32 slots locales por frame, particionados por
  profundidad (la subrutina no toca los locales del llamante; esto
  está fijado por test: 42 sobrevive a una llamada anidada que
  escribe su slot 0 con 7).
- **`LOOP k`:** contador en el tope de la pila; lo decrementa y
  salta si queda > 0 (el cuerpo corre al menos una vez y el contador
  se consume al llegar a 0). Ejemplo: `examples/vm_control_demo.txt`.
- **`READ_LAYER`:** push del nº de neuronas del mismo modelo que la
  indicada (tamaño de su capa). **`SET_PARAM`** (ids 0 i_ext,
  1 v_thresh, 2 tau_m, 3 i_dend) fija parámetros en vivo con error
  si el modelo no los soporta (p. ej. tau_m en Izhikevich).
- **E/S:** `INPUT` lee un número por línea de stdin (EOF o línea no
  numérica = error; fijado por CLI con pipe y con `</dev/null`).
  **`ACT`** fija `base_ext` (a diferencia de `EXCITE`, que suma).
- **`NATIVE_CALL idx argc`** con registro chico: sin/cos/sqrt/exp/
  log/abs/min/max (errores de dominio y de índice desconocido
  fijados). El ensamblador empaqueta `idx*10000+argc`.
- **Depuración:** `TRACE 0|1` vuelca pc/opcode/sp/profundidad a
  stderr (no contamina la salida del programa) y `BREAK` detiene con
  éxito sin ejecutar el resto.

Declarado fuera de esta ola: el compilador `.soma` no emite
CALL/LOOP/NATIVE_CALL (no hay sintaxis en el frontend para ellos;
son opcodes del ensamblador, como las colecciones), y las locales
no se persisten en snapshot (son estado de ejecución, igual que la
pila). Suite: `make test` verde (40 de frontend), ASan/UBSan
limpios.

Sigue pendiente, declarado: la forma literal del Apéndice B,
embeddings semánticos externos con p95 in-process, event-driven
(H3 con sinapsis), régimen cortical robusto, bench a 100k con
sinapsis, validación NEURON y backends de hardware (GPU/Loihi/SpiNNaker).

## 14. Actualización: `engrams` literal y p95 in-process medido

- **Columnas del Apéndice B en `engrams`** (CREATE nuevo + migraciones
  para DBs existentes): `brain_id` (cuerpo de la sesión abierta, o
  `'default'` sin sesión), `tipo` con CHECK de los seis tipos
  (`episodica/semantica/procedimental/asociativa/identidad/emocional`),
  `procedencia` (`session:<id>` si había sesión), `veces_acceso`,
  `ultimo_acceso` y `creado_en`. `MEM_STORE "txt" [tipo]` acepta el
  código de tipo tras la cadena (error si está fuera de 0..5), y
  la sintaxis de cuerpo `recordar "txt" como procedimental
  saliencia = 0.8` (§4.5) ya parsea y compila a ese operandos; tipo
  inválido es error de sintaxis con línea:columna. Cada
  `MEM_RECALL`/híbrida exitosa incrementa `veces_acceso` y fija
  `ultimo_acceso`. Fijado por tests C (consultas SQL directas) y de
  frontend. Desviaciones que quedan: el contenido se llama `text`
  (no `contenido`) y la saliencia `score` (no `saliencia`); las
  sesiones no tienen aún `brain_id`/`session_id` TEXT del diseño.
- **p95 de recuperación in-process:** nuevo
  `benchmarks/bench_recovery_inprocess.py` (+ su C enlazado con la
  VM): misma VM abierta, calentamiento fuera de la medición,
  31 consultas selectivas sobre 10⁴ engramas →
  **p50 5.4 ms, p95 7.0 ms**, dentro del objetivo < 50 ms de §5.7.
  El benchmark de proceso completo sigue en 44–122 ms porque
  incluye arranque y chequeos de backfill al abrir: el cuello no es
  la consulta, es abrir la BD. Eso deja la mitad de recuperación de
  H3 medida y cumplida como operación; queda abierto optimizar la
  apertura (la sesión larga de un cuerpo vivo no paga ese coste).

Sigue pendiente, declarado: el resto de la forma literal del
Apéndice B (nombres `contenido`/`saliencia`, sesiones por
`brain_id`), embeddings semánticos de modelo externo, event-driven
(H3 con sinapsis), régimen cortical robusto, bench a 100k con
sinapsis, validación NEURON y backends de hardware. Suite:
`make test` verde (41 de frontend), ASan/UBSan limpios.

## 15. Actualización: ruido correlado y barrido cortical

- **Mecanismo:** `NetworkConfig.corr_noise_frac` (`--corr-noise-frac`
  en CLI; `corr_noise_frac:` en `.soma`): la varianza total σ² se
  reparte entre una componente gaussiana independiente por
  neurona/paso y una **compartida por paso** sorteada una vez
  (escalas √(1−f) y √f). Con f=0 no se sortea la compartida: el
  flujo de RNG y los resultados son idénticos a los anteriores.
  `noise_sigma`/`adapt_*` también se exponen en `.soma` vía codegen
  C; la VM los rechaza explícitos (no tiene ruido gaussiano).
- **Barrido** (`benchmarks/bench_cortical_sweep.py`, preset
  balanceado, N=1000, 500 ms). Criterio de banda asíncrona útil:
  1–40 Hz, CV-ISI 0.7–1.3, sync < 5, ≥900/1000 activas.
  - Por correlación (i_ext=115): las cinco fracciones quedan **en
    banda**; la tasa sube levemente (17.3 Hz con f=0 → 19.7 Hz con
    f=1) y la sincronía también (3.4 → 5.0).
  - Por drive (corr=0.5): 90 pA → 0.3 Hz (colapso, sync 26.6);
    105 pA → 9.8 Hz pero sync 5.7 y 867 activas (fuera); **115 y
    130 pA en banda**; 150 pA → 41.1 Hz (fuera por tasa).
- **Lectura honesta:** el ruido correlado, tal como está
  implementado (compartido por paso, varianza total constante),
  **no ensancha la ventana por drive**: la transición sigue siendo
  nítida por debajo de ~115 pA y el borde superior lo marca la tasa
  (~140 pA). Lo que sí hace es mover la tasa dentro de la banda y
  subir la sincronía. Ensanchar la ventana pediría otro mecanismo
  (p. ej. homeostasis de tasa a nivel de población o ruido
  correlado con estructura temporal), que queda como trabajo
  futuro; el parámetro queda medido y fijado por tests (determinismo
  con f>0 y validación de rango).

Sigue pendiente, declarado: el resto de la forma literal del
Apéndice B, embeddings semánticos externos, event-driven (H3 con
sinapsis), bench a 100k con sinapsis, validación NEURON y backends
de hardware. Suite: `make test` verde (42 de frontend),
ASan/UBSan limpios.

## 16. Actualización: alias literales, embedder externo y escala 100k

- **Alias literales del Apéndice B como columnas generadas:**
  `engrams.contenido` (=`text`) y `engrams.saliencia` (=`score`);
  en `sessions`, `brain_id` (=`brain`), `session_id` (=CAST(id))
  y `estado` ('abierta'/'cerrada' desde `closed`), en CREATE nuevo
  y por migración en DBs existentes. La forma operativa no cambia
  (siguen siendo `text`/`score`/`brain`/`closed`); lo literal del
  diseño queda consultable sin romper código. Fijado por consulta
  SQL directa en el test C de metadata.
- **Embedder externo enchufable (§5.3):** si `SOMA_EMBED_CMD` está
  en el entorno, cada embedding delega en ese comando del operador
  (texto por stdin → 64 floats por stdout, normalizados); cualquier
  fallo cae al hashing interno. Es configuración de confianza del
  operador (se ejecuta vía `/bin/sh -c`): un script recuperado no la
  controla, aunque un hijo sandboxeado hereda el entorno. Coste: un
  fork+exec por vector (el backfill con embedder externo es lento;
  aceptable en prototipo). Fijado por test de frontend: con un
  embedder que mapea gato/felino al mismo eje, la consulta
  «felino» casa con el documento «gato duerme» con score exacto
  0.7 (coseno 1, sin hit textual), y con un comando inexistente el
  sistema sigue funcionando con hashing.
- **Escala 100k medida** (`benchmarks/bench_100k.py`): N=100000,
  p=0.0001 → 999286 sinapsis, régimen esparso del bench de red.
  Cada corrida paga la generación O(N²) (~49 s de CPU, 10¹⁰ pares
  sorteados); el marginal por paso por diferencia entre 100 y
  200 ms biológicos es **17.5 ms/paso** (5.7M neuronas-paso/s,
  57M sinapsis-paso/s). El barrido de ~10⁶ sinapsis por tick
  domina sobre el kernel de neuronas: es exactamente el coste que
  el event-driven de §5.4 debe eliminar, y queda como número de
  referencia para esa ola.
- **NEURON:** no está instalado en esta máquina (ni `nrniv` ni el
  módulo de Python), así que la validación contra NEURON no se
  ejecutó; la de Brian2 (§8) sigue siendo la comparación externa.

## 17. Actualización: forma física literal migrada y validación NEURON ejecutada

- **Migración física a literal** (al abrir cualquier BD escribible,
  antes del CREATE vigente; idempotente):
  - `engrams`: renombre físico `text→contenido`, `score→saliencia`
    (con `table_xinfo` para detectar la forma vieja y soltar antes
    las columnas generadas alias de la ola anterior). Todo el SQL
    operativo usa ya los nombres del diseño.
  - `brains`: rebuild transaccional a
    `(id TEXT PK, nombre, version, dim_embedding CHECK 8..4096,
    creado_en TEXT, actualizado_en TEXT)`; `sessions` a
    `(id TEXT PK, brain_id FK, inicio, fin, estado CHECK,
    version_inicio, pid, host)`, y las tablas hijas del registro
    (`bodies`, `layers`, `plasticity_rules`, `synapses`, `metrics`)
    se reconstruyen con FK a `brains(id)`/`sessions(id)` TEXT,
    preservando ids y filas. Con FK apagadas durante el movimiento
    y `foreign_key_check` limpio al terminar (verificado en la
    sonda manual). Las BDs muy viejas sin tablas hijas se crean
    vacías con la forma vieja para que el rebuild no falle.
  - El código usa ya la forma literal: sesiones con id TEXT
    (siguiente entero libre), `estado`/`fin`, `pid`/`host`,
    `actualizado_en` al commitear, y `audit_log`/`metrics` enlazan
    `session_id` como TEXT.
  - Fijado por test C con una BD construida en el esquema viejo por
    SQL directo: tras abrir, `brains.id='viejo'` con versión y
    `dim_embedding` migrados, la sesión migrada sigue `abierta`
    (reabrir conflicta) y el engrama migrado es recuperable.
  - Desviaciones que quedan, declaradas: timestamps REAL en las
    tablas del prototipo (`snapshot_*`, `metrics`/`audit_log`/
    `recalls`), `scripts`/`script_versions`/`recalls` con columnas
    del prototipo, y `engram_vectors` BLOB en lugar de `vec0`.
- **NEURON descargado e instalado** en un venv aislado
  (`uv venv` + `uv pip install neuron` → NEURON 9.0.2; el pip del
  sistema está bloqueado por PEP 668). Nada del sistema se toca.
- **Validación cruzada ejecutada** (`benchmarks/bench_neuron.py`):
  sección pasiva con τ=20 ms y R=100 MΩ (geometría/conductancia
  equivalentes al LIF de Soma), 250 pA constantes. Resultado:
  v(10 ms) NEURON −60.168 mV vs Soma −60.144 mV (**Δ=0.023 mV**) y
  cruce de −55 mV a 18.350 ms vs 18.300 ms (**Δ=0.05 ms**). Dos
  escollos reales encontrados y corregidos en la sonda: la
  conversión de unidades (250 pA = 0.25 nA) y que `finitialize`
  parte de `v_init` (−65 por defecto), no de su argumento; con
  `h.v_init=-70` la trayectoria calza la exponencial analítica.

Sigue pendiente, declarado: las desviaciones menores de arriba
(timestamps REAL, formas de `scripts`/`recalls`, `vec0`), un modelo
semántico propio empaquetado, event-driven (H3 con sinapsis) y
backends de hardware. Suite: `make test` verde (43 de frontend),
ASan/UBSan limpios.

## 18. Actualización: tablas del prototipo literales y vec0 integrado

Cierra las tres desviaciones declaradas en §17 (ts REAL,
`scripts`/`recalls`, `vec0`):

- **Migración de tablas del prototipo** (`vm_migrate_prototype_tables`,
  tras las ALTER y antes de los backfills; transaccional e
  idempotente por detección con `table_xinfo`):
  - `scripts`/`script_versions` a la forma del diseño
    (`brain_id`/`nombre` con UNIQUE por cuerpo —el prototipo guarda
    bajo `'default'`— y `script_id`/`fuente`/`padre_hash`/
    `procedencia`/`capacidades_json`/`aprobado`/`creado_en TEXT`).
    El código consulta siempre la última versión por JOIN.
  - `recalls` literal: una fila por operación con `session_id` TEXT,
    `consulta`, `limite`, `candidatos_json`/`elegidos_json` (arrays
    de ids), `usado` y `ts` TEXT. El replay muestreado lee los
    elegidos con `json_each`. Los scores viejos no se conservan en
    la migración (solo el id elegido).
  - `consolidations` literal (entradas/fusiones/promociones/podas/ts
    TEXT/detalle) y ts TEXT en `metrics`, `audit_log` y
    `engrams.creado_en/ultimo_acceso` (con triggers FTS recreados
    tras el rebuild de `engrams`).
  - Fijado por test C con una BD construida en el esquema viejo por
    SQL directo (scripts, recalls, consolidations, metrics y
    audit_log viejos): tras abrir, todo es literal, el script
    migrado sigue ejecutable en sandbox y una recuperación nueva
    escribe la fila literal.
- **vec0 (sqlite-vec) integrado:** `extensions/vec0.so` (v0.1.9
  compilado desde la amalgama contra SQLite 3.45.1) se commitea en
  el repo y se carga si está (`SOMA_VEC0_PATH`, junto al ejecutable
  o en el cwd); crea `engram_vec USING vec0(embedding float[64])`
  con backfill desde `engram_vectors`, doble escritura al almacenar
  (con `sqlite3_bind_int64`: con double, vec0 rechaza el rowid en
  silencio) y limpieza al olvidar/consolidar. La recuperación lo
  usa como etapa KNN entre FTS5 y el índice de dimensiones cuando
  la extensión cargó. Sin extensión, el sistema degrada a
  FTS5+dims sin cambios. Verificado: demo híbrida con 2 filas en
  `engram_vec` y vecino KNN correcto; el test C afirma el conteo
  vec0 solo si la extensión cargó en ese entorno.
- Desviaciones aceptadas y declaradas: `hash` sin UNIQUE en
  `script_versions` (re-guardar el mismo cuerpo crea versión nueva
  con el mismo hash; con UNIQUE el CLI de scripts falla),
  `recalls.session_id` NULL sin sesión, `bytecode` siempre NULL
  (se guarda la fuente) y `aprobado` siempre 0. Queda además
  `engram_vectors` BLOB en paralelo a `engram_vec`. (Cierre
  posterior, mismo día: `schema_migrations.aplicada_en` también
  pasó a TEXT con su migración; no queda ningún ts REAL.)

Sigue pendiente, declarado: esas desviaciones menores, un modelo
semántico propio empaquetado, event-driven (H3 con sinapsis),
solver RK4 por etapas con corrientes variables dentro del paso
en par/red (ya hay midpoint/RK4 verdaderos en neurona única LIF y
en par/red con la corriente congelada por paso) y backends de
hardware. Suite:
`make test` verde (43 de frontend), ASan/UBSan limpios.

## 19. Actualización: generador O(E) de conectividad

`random`/`spatial`/`layered` ya no barre los N² pares: por fila
salta geométricamente entre candidatos Bernoulli(p) (spatial con
envolvente p y thinning exp(−d/σ) exacto; layered solo visita el
bloque de la capa siguiente). Misma distribución por par; el
consumo de RNG cambia (las semillas producen otra realización:
conteos fijados actualizados, p. ej. 10056 sinapsis a N=1000/p=0.01
y 1026 a N=100/p=0.1; el ejemplo 5 con p=1 no cambia). El espejo
VM replica el algoritmo y la equivalencia C↔VM sigue fijada por
tests en las cinco topologías. Medido en esta PC: generación a
100k neuronas de ~49 s a **0.42 s** de wall total, y a 200k de
192.8 s a **1.94 s** con la misma RSS (~216 MB); el marginal de
simulación por paso no cambia (17.8 ms/paso a 10⁶ sinapsis). El
techo práctico pasa a ser memoria/simulación en vez de generación
(ver `BENCHMARK_maximo_SOMA.md` §8). Casos densos p≥1 conservan el
barrido directo (ahí E≈N² y no hay nada que ahorrar).

## 20. Actualización: control de flujo en el cuerpo (2026-12-16)

El cuerpo de un `.soma` deja de ser una lista fija de sentencias. La
sintaxis sigue el Apéndice A de la tesis y compila a opcodes que la VM
ya tenía; solo vía `soma vmrun` (la vía C lo rechaza con su mensaje).

- **Lenguaje:** `[var] x = expr`, `si`/`sino`/`sino si`, `mientras`,
  `para i en rango(inicio, fin, paso)`, `imprimir(...)` y comentarios
  `#`. Expresiones con la precedencia del Apéndice A y lecturas
  `spikes(i)`, `voltaje(i)`, `recuperar("txt")` y `leer_entrada()`,
  más las ocho funciones de `NATIVE_CALL`. `y`/`o` cortocircuitan con
  saltos (los opcodes `AND`/`OR` evalúan ambos lados).
- **Cambio de conducta:** una palabra desconocida en el nivel superior
  es un error con línea y columna. Antes se saltaba en silencio, y una
  errata como `mientra c { ... }` ejecutaba el bloque una vez. Dentro
  de los bloques declarativos se sigue ignorando.
- **Fijado por test:** 15 tests (`TestBodyControl`), entre ellos que
  1000 vueltas de `pensar 1` dan los mismos spikes y voltaje que
  `pensar 1000`, y que 300 vueltas con casi todas las sentencias no
  desbordan la pila de 256 huecos.
- **Demo:** `examples/vm_aprende_demo.soma` ajusta su corriente hasta
  disparar 10 veces cada 200 ms (260 pA en 11 intentos) y guarda un
  engrama. Es un controlador proporcional escrito en el lenguaje, no
  plasticidad sináptica.
- NEURON pasa a instalarse en `.venv/` dentro del repo (el venv de
  `/tmp` se había borrado); la validación repite Δv=0.023 mV y
  Δcruce=0.05 ms.

## 21. Actualización: funciones `fn`/`retorna` (2026-12-16)

- **Lenguaje:** `fn nombre(params) { ... }` en el nivel superior, con
  valores por defecto constantes y anotaciones `entero`/`decimal`/
  `booleano` (documentales, sin comprobar). Recursión directa y mutua;
  el orden de declaración no importa. Sin `retorna`, el valor es 0.
- **Ámbito (decisión propia; la tesis no lo define):** asignar dentro
  de una `fn` crea una local de esa llamada y las globales son de solo
  lectura, por familiaridad con Python (P1). El compilador exige que
  toda local tenga valor antes de usarse, porque la VM no limpia los
  locales entre llamadas y se leería el de una anterior.
- **Errores:** los de sintaxis y uso (aridad, función o variable
  desconocida, parámetro repetido, `retorna` fuera de `fn` o dentro de
  `en_transaccion`, exceso de locales) llevan línea y columna. También
  los de ejecución (`error VM l4:c16: division por cero`): el compilador
  anota cada instrucción con una marca `#@línea:columna`, que el
  ensamblador guarda y la VM devuelve con `vm_error_position`.
- **Tres fallos anteriores encontrados y corregidos:**
  - La VM admite 64 llamadas anidadas, pero `vm->locals` reservaba 64
    marcos contando el principal: a profundidad 64, `LOAD`/`STORE`
    accedían fuera del array. Confirmado con UBSan (`index 2048 out of
    bounds`) y fijado por test C a la profundidad máxima exacta.
  - El CLI mostraba un volcado de Python ante un error de sintaxis:
    capturaba el `SyntaxError` de Python y no el del parser de Soma.
  - El ensamblador tomaba por comentario un `#` dentro de un texto, y
    `recordar "tarea #1"` no ensamblaba.
- **Fijado por test:** 20 tests (`TestFunctions`) y dos bloques en
  `test_vm.c` (profundidad máxima y posición de errores).
- **Demo:** `examples/vm_funciones_demo.soma` busca por bisección
  recursiva la corriente que da 60 Hz (300.879 pA).

Sigue pendiente, declarado: argumentos por nombre, `nulo`, listas y
diccionarios, textos como valores y salida de texto. Suite:
`make test` verde (80 de frontend); `test_vm` limpio con ASan/UBSan.

## 22. Actualización: textos como valores (2026-12-16)

Cierra los «textos como valores y salida de texto» que la sección 21
dejaba pendientes. Solo vía `soma vmrun`.

- **Lenguaje:** un valor es un número o un texto, en variables,
  parámetros, `+`, comparaciones, condiciones e `imprimir`. Funciones
  nuevas: `leer_texto`, `hay_entrada`, `texto`, `numero`, `es_numero`,
  `longitud`, `contiene`, `minusculas`, `recuperar_texto` y
  `recuperar_similar`. El texto de `recordar` y `recuperar*` puede ser
  cualquier expresión. No hay conversiones implícitas: sumar un texto y
  un número es un error con línea y columna.
- **Representación:** la pila sigue siendo de `double`. Un texto es un
  NaN con etiqueta propia y el índice de su contenido; la VM normaliza
  los NaN que llegan de fuera, así que una entrada como `nan(0x4...)`
  no puede hacerse pasar por un texto. Las operaciones numéricas
  rechazan los textos en un único punto (`vm_pop`).
- **Memoria:** recolector de marcado y barrido entre instrucciones, con
  límites de 1 MiB por texto y 64 MiB en total. Un test genera unos
  400 MB de textos temporales sin alcanzar el límite.
- **Opcodes:** `PUSH_TEXT`, `INPUT_TEXT`, `INPUT_READY`,
  `MEM_RECALL_TEXT` y `MEM_RECALL_SIMILAR`; los `MEM_*` existentes
  aceptan el texto desde la pila.
- **Fallos anteriores encontrados y corregidos:**
  - `%` y `_` actuaban como comodines al recuperar: `"100%cien"`
    encontraba «100 por cien».
  - La búsqueda híbrida partía las palabras en las letras con tilde o
    eñe, y buscar «ñandú» no encontraba «ñandú».
  - Un script lanzado con `ejecutar` heredaba la entrada estándar y
    podía leer las líneas destinadas al programa que lo llamaba.
- **Cambio de conducta:** `\` inicia un escape en los textos de `.soma`
  (antes era literal), como pide el Apéndice A.
- **Recuperación:**
  - La búsqueda literal ignora mayúsculas también en letras con tilde
    (`LIKE` solo lo hace en ASCII) y ya no limita la consulta a 50 000
    bytes.
  - El embedding por hashing (v3) normaliza las palabras en vez de
    partirlas en las tildes. Los vectores guardados se recalculan una
    vez al abrir la base. Al hacerlo apareció otro fallo: vec0 rechaza
    `INSERT OR REPLACE`, así que su índice se vacía y se copia entero.
  - `recuperar_similar` devuelve `""` si ningún recuerdo comparte una
    palabra con contenido con la consulta. Con embedder externo basta también un
    coseno de 0.5 (`SOMA_SIMILAR_MIN`); el del hashing es demasiado
    ruidoso para servir de umbral.
- **Léxico español** (`src/runtime/lexicon.c`, sin dependencias):
  - Formas: autómata mínimo de 0.5 MB con unas 567 000 formas y su lema,
    compilado del diccionario hunspell. Relaciona `llamo` con `llama` y
    separa `libro` de `libre`.
  - Sinónimos: OpenThesaurus-es filtrado por solapamiento de vecinos
    (coche/automóvil 0.73; llamar/gustar 0.10; umbral 0.20), más una
    lista propia editable.
  - Medida con pares de palabras elegidos a mano, en ambos sentidos: en
    los usados para ajustar, 304 de 306 (146 de 306 sin léxico); en otros
    que no se usaron para diseñarlo, 104 de 118. Estos últimos sirvieron
    para corregir un defecto y añadir un sinónimo (antes, 100 de 118), así
    que ya no son una prueba ciega. Casi todos los fallos que quedan son
    palabras ambiguas (`vino`, de beber o de venir).
  - Coste: unos 20 ms por consulta con 10⁴ engramas.
- **Límites conocidos:** compara palabras, no el sentido de la frase. El
  léxico no desambigua y solo cubre el español.
- **Fijado por test:** 30 tests (`TestTexts`) y `test_vm_texts` en C.
- **Demo:** `examples/vm_dialogo_demo.soma` guarda lo que se le cuenta
  y responde con el recuerdo más relacionado, también en una ejecución
  posterior. Recupera frases guardadas; no genera respuestas propias.

Sigue pendiente, declarado: listas y diccionarios, `nulo`, argumentos
por nombre, y subcadenas y reemplazo de textos. Suite: `make test`
verde (110 de frontend), también con ASan/UBSan.

## 23. Actualización: listas y diccionarios (2026-12-16)

- **Lenguaje:** `[a, b]`, `{clave: valor}`, `x[i]`, `x[i] = v`, listas
  dentro de listas, `+` entre listas, igualdad por contenido y
  `para x en` sobre listas, claves de diccionario y letras de un texto.
  Funciones nuevas: `agregar`, `quitar`, `claves`, `ordenar`, `copiar`,
  `obtener`, `unir`, `dividir` y `trozo`; las tres últimas cubren también
  las subcadenas y el reemplazo que faltaban en los textos.
- **Semántica (decisión propia; la tesis no la define):** referencias,
  como en Python. Una función puede modificar la lista que recibe, pero
  sigue sin poder reasignar una global.
- **VM:** las colecciones pasan de ser un número suelto (máximo 64, de
  4096 elementos numéricos, sin liberar) a valores con etiqueta, sin más
  límite que 64 MiB en total, recogidos por el mismo recolector que los
  textos, también si se contienen a sí mismos. Los diccionarios usan un
  índice hash y conservan el orden de inserción.
- **Verificación:** 18 tests (`TestCollections`), un bloque en C y 400
  programas aleatorios comparados con Python: 14 853 resultados iguales,
  con ASan/UBSan y el recolector forzado en cada instrucción.
- **Coste medido:** un millón de `agregar` en 0.26 s; un diccionario de
  200 000 claves, llenado y leído, en 0.47 s (proceso completo).
- **Arreglado:** un error de sintaxis al final del fichero decía `l0:c0`,
  y una expresión con cientos de niveles sacaba un volcado de Python.
  Otros 20 000 programas mal formados al azar no provocan ninguno.
- **Demo:** `examples/vm_listas_demo.soma`, respuesta de una neurona LIF a
  cinco corrientes (dispara desde 200 pA).

Sigue pendiente, declarado: `nulo`, argumentos por nombre, acceso con
punto y guardar colecciones en la memoria. Suite: `make test` verde (128
de frontend), también con ASan/UBSan.

## 24. Actualización: aprendizaje por recompensa y CI (2026-12-16)

- **R-STDP con traza de elegibilidad:** con `aprender_con_recompensa(τ)`,
  el STDP pairwise deja de cambiar el peso y se acumula en una traza
  `e` que decae con τ. `recompensar(r)` aplica `w ← w + r·e` (con
  límites) y borra las trazas. Las inhibidoras no aprenden. Solo VM.
- **Red desde el programa:** `conectar(pre, post, nS)`, `conexion`,
  `peso`, `fijar_peso`, y `azar`/`semilla` para explorar de forma
  reproducible.
- **Tarea de la demo:** dos señales y dos respuestas que se inhiben.
  El programa solo dice si acertó. Tras 100 ensayos se invierte la
  regla. Media de aciertos por bloque de 20 ensayos, 20 semillas:

  | Condición | Regla 1 (bloques 1–5) | Regla inversa (bloques 1–5) |
  |---|---|---|
  | Con recompensa | 17.4 / 20 / 20 / 20 / 20 | 0.3 / 6.3 / 16.4 / 19.6 / 20 |
  | Sin recompensa | 9.1 / 8.9 / 9.2 / 9.8 / 9.3 | 9.2 / 9.6 / 9.1 / 9.6 / 8.8 |
  | Solo premio | 15.1 / 19.5 / 20 / 20 / 20 | 0 / 0 / 0 / 0 / 0 |
  | Premio 1 s tarde, τ = 1000 ms | 15.8 / 20 / 20 / 20 / 20 | 0.5 / 5 / 9.9 / 13.7 / 18.4 |
  | Premio 1 s tarde, τ = 200 ms | 9.2 / 9.3 / 10 / 11.2 / 10.8 | 7.4 / 8.6 / 8.2 / 8.9 / 8.7 |

- **Alternativa descartada con datos:** acumular solo la parte causal
  del STDP. Parecía evitar trazas negativas por actividad sin relación,
  pero con el mismo ruido acaba en 16.1 y 15.8 aciertos frente a 20 y
  20: premia también a la respuesta que no ganó.
- **Alcance:** es una asociación de cuatro neuronas, no una tarea
  compleja. Depende de que haya exploración: con poco ruido no consigue
  invertir la regla. Los parámetros se eligieron con esas 20 semillas;
  con otras 40 no usadas antes, el último bloque de ambas reglas llega
  a 20 de 20 en todas.
- **CI:** GitHub ejecuta la suite y la pasada ASan/UBSan en cada subida.

Suite: `make test` verde (137 de frontend), también con ASan/UBSan.

## 25. Actualización: crecimiento de la red (2026-12-16)

- **VM:** los arrays de neuronas y sinapsis pasan de tamaño fijo (1024 y
  4096) a dinámicos, con tope de 100 000 y un millón. Resultados
  idénticos a los de antes y un coste por paso parecido (hasta un 10 %
  más en una red de 800 neuronas y 4000 sinapsis).
- **Lenguaje:** `crear_neurona`, `brotar`, `podar`, `desconectar`,
  `neuronas` y `conexiones`. `brotar` es sinaptogénesis hebbiana: une
  las parejas no conectadas con mayor producto de actividad reciente
  (τ = 100 ms). El hueco de una conexión eliminada se reutiliza. La red
  crecida se guarda en el snapshot y sigue en otra ejecución.
- **Tarea de la demo:** la señal 0 pide la respuesta 2, la 1 también, y
  las dos juntas, la 3. Con conexiones directas excitadoras que se suman
  no puede resolverse: si cada señal favorece la 2, juntas la favorecen
  más. Aprende primero las señales sueltas y después las tres
  combinaciones. Al fallar el conjunto sabiendo las partes, crea una
  neurona que exige ambas señales.
- **Resultado** (último bloque de 30 ensayos, 40 semillas no usadas para
  ajustar): **26.0 aciertos** creciendo (entre 15 y 30; siempre una
  neurona nueva) frente a **14.0** con la misma red sin crecer (entre 6
  y 21; el máximo teórico sin la combinación es 20, más azar).
- **Lo que no funcionó, en orden:** crecer tras una racha de fallos
  (10 de 30, atascada en una sola respuesta); premiar la sorpresa y
  explorar más al fallar (16.4); añadir aprendizaje por etapas (15.2).
  Lo que lo resolvió fue cambiar el disparador: crecer en cuanto se
  conocen las partes y falla el conjunto.
- **Límites:** el disparador es una regla escrita en el programa, no algo
  que la red descubra. Es sensible a los parámetros: con un 17 % más de
  conductancia hacia la neurona nueva, baja a unos 10 aciertos. Es una
  tarea mínima, de cuatro neuronas más una. No hay periodos críticos ni
  baja de neuronas.

Suite: `make test` verde (146 de frontend), también con ASan/UBSan.

## 26. Actualización: aprender sin olvidar (2026-12-16)

Aborda tres límites de la sección 25: demo frágil, regla de crecimiento
escrita en cada programa y tareas mínimas.

- **`calibrar(neurona)`:** simula una copia aislada de la neurona con sus
  entradas al ritmo al que acaban de disparar y busca la mayor
  conductancia con la que calla si falta alguna. En la tarea de la
  sección 25, prototipo con 20 semillas: con fuerza inicial 7, 35 % de
  aciertos sin calibrar y 87 % calibrando; igual de bien hasta 40.
- **`aprender_caso(casos, entradas, salidas, r)`:** premia la sorpresa,
  crea una neurona si la media del caso cae más de 0.5 por debajo de la
  de sus partes, y deja intactas las conexiones directas al practicar un
  caso que ya tiene neurona.
- **Plasticidad por conexión** (`plasticidad`, `fijar_plasticidad`), en
  todos los modos de plasticidad de la VM y guardada en el snapshot.
- **Tarea:** 8 señales sueltas con una de 4 respuestas y, después, 10
  parejas cuya respuesta nunca es la de sus partes; todo al azar según
  la semilla. Examen con poco ruido, media de 40 semillas no usadas para
  ajustar:

  | | Sueltas, antes | Sueltas, al final | Parejas |
  |---|---|---|---|
  | `aprender_caso` | 99.6 % | 97.4 % (mín. 88) | 93.4 % (mín. 80) |
  | Solo R-STDP con sorpresa | 99.6 % | 49.4 % (mín. 18) | 65.5 % (mín. 38) |

  El control muestra olvido catastrófico: aprender las parejas borra la
  mitad de lo que sabía.
- **Alternativas medidas (10 semillas):** congelar las conexiones al
  crecer acierta algo más, pero al cambiar dos reglas se queda en 70 %
  frente a 89 %. Crecer por una sorpresa puntual creaba el triple de
  neuronas y no pasaba del 42 %.
- **Robustez** (versión reducida, 10 semillas): entre 95 y 100 % con
  conexiones directas de 10 a 30 nS; 80 % con 40 nS y 70 % con 60.
- **Límites:** memoriza casos, uno por neurona; no generaliza a
  combinaciones no vistas ni aprende secuencias. La neurona de cada caso
  supone que sus entradas empiezan a la vez. El umbral para crecer es
  una constante, aunque entre −0.4 y −1 el prototipo no cambiaba.

Suite: `make test` verde (154 de frontend), también con ASan/UBSan.

## 27. Actualización: un diálogo que aprende, combina y distingue el orden (2026-12-17)

Aborda los límites de la sección 26: memorizaba casos sin generalizar a
combinaciones no vistas ni aprender secuencias. Todo está escrito en el
propio lenguaje (`examples/vm_dialogo_aprende_demo.soma`), salvo una nativa
nueva y dos arreglos del runtime.

- **Respuestas por partes:** una neurona por palabra de la entrada y otra
  por cada palabra de la respuesta en cada posición. La respuesta se lee
  posición a posición (gana la de más spikes; un empate o el marcador de
  fin la cierran).
- **Regla contrastiva:** practicar es dejar que la red conteste sola y
  `recompensar(-1)`, y después empujar la respuesta correcta 1 ms tras las
  palabras y `recompensar(1)`. Lo que ya acertaba se compensa; lo que
  falla cambia. Se practica hasta ganar con una holgura de 6 spikes, y
  `aprender_caso` hace crecer la red si no lo consigue.
- **Sinónimos:** nativa 42, `parecido(a, b)`, que expone la relación del
  léxico (1 igual, 0.9 otra forma, 0.7 raíz aparente, 0.6 sinónimo, 0
  nada). Una palabra nueva con parecido entre 0.6 y 1 comparte la neurona
  de la conocida. Las palabras con tilde diacrítica (qué, cómo, té, tú…)
  solo se parecen a sí mismas: el léxico compara sin tildes y unía «cómo»
  con «comes» (de comer), lo que confundía «cómo te llamas» con «qué comes».
- **Orden bajo demanda:** si dos lecciones tienen las mismas palabras en
  otro orden y otra respuesta, ese conjunto pasa a representarse solo por
  sus parejas de palabras seguidas. Con palabras y parejas juntas las
  palabras sueltas empataban las dos respuestas (8 %); con parejas siempre,
  el diálogo general bajaba del 100 % al 88 % con 6 frases.
- **Runtime, desnormales:** un decaimiento exponencial acababa en números
  desnormales, ~100 veces más lentos: eran el 90 % del tiempo del diálogo.
  `syn_flush` los pone a 0 por debajo de 1e-200 en la vía C, la VM y el
  kernel de eventos: salidas idénticas bit a bit en 25 configuraciones y
  la misma conversación en 5.8 s en vez de 40 s.
- **Runtime, trazas de triplet congeladas** (fallo previo, más frecuente
  con el corte anterior): una sinapsis quieta se saltaba el decaimiento de
  sus trazas aunque un spike post las subiera a 1, y el siguiente spike pre
  deprimía de más (0.5 → 0.488 tras 1 s de silencio). Ahora solo es quieta
  con las trazas a 0, en C y en la VM; las redes triplet cambian menos de
  un 1 % de spikes y pairwise/BCM salen idénticas.
- **Resultados** con semillas no usadas para ajustar, tras 3 rondas en las
  que el usuario corrige solo al fallar:

  | Tarea | Semillas | Aciertos | Mínimo | Referencia |
  |---|---|---|---|---|
  | 6 frases | 12 | 94.7 % | 83 % | antes de esta ola, 96 % (4 semillas de ajuste) |
  | 10 frases | 12 | 93.3 % | 80 % | antes, 80 % |
  | 16 frases | 4 | 83 % | 75 % | antes no terminaba |
  | Combinaciones nunca vistas, 4×4 animal-color | 12 | 100 % | 100 % | azar, 6 % |
  | Combinaciones nunca vistas, 6×6 | 12 | 100 % | 100 % | azar, 3 % |
  | Mismas palabras en otro orden, 3 parejas | 12 | 100 % | 100 % | sin orden, 50 % como mucho |
  | Mismas palabras en otro orden, 5 parejas | 12 | 100 % | 100 % | sin orden, 50 % como mucho |

- **Límites:** cada conversación tarda más cuantas más lecciones tiene,
  por los repasos (con 16 frases, de 10 a 15 minutos y 83 % de aciertos). Generaliza por palabras y posiciones, no por
  significado; los sinónimos dependen del léxico.

Además se corrigió documentación desfasada (comentarios de `vm.h`, tablas
de la guía) y se añadió `SOMA_VM_explicada.md`, una explicación completa de
la VM para quien continúe el proyecto. Fallos previos detectados al
escribirla y aún sin arreglar (sección 13 de ese documento y §15 de la
guía): sesiones sin cerrar que bloquean el cuerpo, fechas en tiempo
simulado, recuperación sin filtrar por cuerpo y Hodgkin-Huxley que pierde
spikes con `dt` > 0.025 ms.

Suite: `make test` verde (159 de frontend), también con ASan/UBSan.

## 28. Actualización: fallos previos arreglados (2026-12-17)

Los cuatro fallos que la sección 27 dejaba pendientes, arreglados en la
misma rama antes de fusionarla:

- **Hodgkin-Huxley perdía spikes con `dt` > 0.025 ms:** solo se miraba el
  cruce de 0 mV en el último subpaso de integración. Ahora cuenta el de
  cualquier subpaso: 69–70 spikes por segundo con 10 µA/cm² y cualquier
  `dt` (antes 19 con `dt` 0.1). `example_hh.soma` pasa de 4 a 14 spikes en
  200 ms, igual por la vía C y la VM; una HH calibrada responde con 29
  spikes en vez de 1.
- **Una sesión sin cerrar bloqueaba el cuerpo para siempre:** al terminar
  el programa se marca `abortada`, y al abrir se abortan las de procesos
  muertos de la misma máquina (comprobado con `kill -9`). La de un
  proceso vivo, o de otra máquina, sigue dando conflicto.
- **Fechas en tiempo simulado:** la base de datos guarda ahora la fecha
  real en UTC, ISO 8601 con milisegundos, que SQLite entiende
  (`date(creado_en, 'localtime')`), base de la memoria episódica que
  vendrá. Las filas viejas conservan el formato anterior.
- **Recuerdos compartidos entre cuerpos:** cada cuerpo (el de la sesión, o
  `default`) solo guarda, busca, olvida y consolida sus recuerdos, en las
  cuatro formas de recuperar.

Quedan sin arreglar tres fallos menores (sección 13 de
`SOMA_VM_explicada.md`): `cargar` renumera las conexiones, una sinapsis
básica y una química entre la misma pareja impiden `guardar`, y un script
con más de 64 KB de salida se da por agotado.

Suite: `make test` verde (160 de frontend), también con ASan/UBSan.

## 29. Actualización: voz dentro del runtime (2026-12-17)

El cuerpo puede oír y hablar: `escuchar([wav])` y `decir(x [, wav])` son las
nativas 43 y 44 de la VM. Todo va dentro del proceso, sin programas externos:
whisper.cpp (submódulo, enlazado estático) reconoce la voz, libespeak-ng la
sintetiza y libpulse-simple abre micrófono y altavoz.

- `escuchar()` graba del micrófono desde que empiezas a hablar hasta 0,8 s de
  silencio (espera como mucho 10 s a que empieces y 30 s en total) y devuelve el
  texto. `escuchar("frase.wav")` transcribe un WAV (PCM de 16 bits o float de 32,
  cualquier frecuencia y canales). `decir(x)` habla por el altavoz y espera; un
  número se dice tal cual. `decir(x, "salida.wav")` lo escribe en mono a
  22 050 Hz sin sonar.
- **Velocidad:** el codificador de whisper trabaja sobre 30 s fijos. Recortar
  `audio_ctx` a la duración de la frase + 64 baja de ~21 s a ~3 s por frase de
  4 s (modelo small, 4 núcleos, carga incluida), a cambio de algo de precisión
  en frases muy cortas; `SOMA_VOZ_COMPLETO=1` desactiva el recorte (~7 veces más
  lento). Los modelos `base` son más rápidos pero entienden bastante peor (en
  una grabación de 5 s: 1,8 s con `base-q5_1` frente a 6,6 s con
  `small-q5_1`): se descartaron para conversar, aunque sirven para el banco.
- **Alucinaciones:** con silencio o ruido whisper devuelve «[Música]» o
  «[Silencio]». Se filtra por energía (pico < 0,003 → `""` sin llegar a cargar
  el modelo), por `no_speech_prob` > 0,6 y quitando `[…]`, `(…)` y `*…*`.
- **Síntesis:** espeak-ng es inmediata pero robótica (las palabras sueltas se
  oyen mal; los tests usan frases largas). Piper sonaría mejor, pero no está
  instalado ni integrado.
- **Tests (`TestVoice`), sin micrófono ni altavoz:** ida por WAV (cabecera,
  mono a 22 050, número, texto vacío, error al no poder crear), rechazos de
  argumentos, silencio → `""` sin modelo, error claro si falta el modelo, la
  demo compila a `NATIVE_CALL 43/44`, y una ida y vuelta `decir`→`escuchar`
  con el modelo real (se salta si no está).

La ola añadió además herramientas para trabajar con la voz del usuario:

- `soma_sim grabar WAV`: graba como `escuchar()` pero guarda el audio.
- **Banco de voz:** `benchmarks/frases_voz.txt` (15 frases), `grabar_voz.sh` las
  graba una a una y `bench_voz.py` compara modelos de whisper sobre esas mismas
  grabaciones (exactitud, parecido y tiempo; `DETALLE=1` lista cada frase).
  `bench_voz.c` hace la transcripción, con la carga del modelo medida aparte.
- **Datos para clonar la voz:** `tools/voz_dataset.py` corta una grabación
  larga por sus pausas (frases de 2 a 12 s), la deja mono a 22 050 Hz y la
  transcribe con contexto completo en formato LJSpeech (`wavs/0001.wav` y
  `metadata.csv` con `0001.wav|texto`), que es lo que entrena una voz Piper.
  Ejemplo real: `whatsapp.wav` (367 s, 16 kHz) → 42 frases, 278 s útiles.

Pendiente: probarlo con voz real por micrófono (solo se comprobó que el
micrófono abre y devuelve `""` en silencio), entrenar y probar la voz Piper, y
publicar.

Suite: `make test` verde (164 tests), también con ASan/UBSan.

## 30. Actualización: un asistente escrito en Soma (2026-12-17)

Tras la voz (§29), la rama `voz` añadió lo que necesita un asistente y lo juntó
en un programa del propio lenguaje, `examples/asistente.soma`. Decisión del
usuario: todo se hace con Soma, sin modelos de lenguaje externos ni híbridos;
lo que el asistente entiende lo aprende la red de las correcciones, sin
preentrenar.

- **Persona** (versión 0.2.0): `persona { nombre, voz, velocidad, tono, estilo }`
  y `persona(clave)`. El compilador lo pone como primera sentencia del cuerpo
  (nativa interna 45, no invocable por el usuario); la VM guarda el diccionario
  como raíz del recolector. Voz, velocidad y tono mandan sobre `SOMA_VOZ*` y se
  comprueban al declararse (una voz que espeak-ng no tiene es error en esa
  línea). No se persiste: es parte del programa.
- **Memoria episódica** (0.2.0): `interlocutor([nombre])`, `recuerdos(quien
  [, cuando])`, `quien_dijo(t)` y `cuando(t)` (nativas 47–50). Columna nueva
  `engrams.quien` (extensión del Apéndice B; `procedencia` sigue siendo la
  sesión). Los periodos (`hoy`, `ayer`…) se calculan en SQL con hora local y
  excluyen las filas viejas con tiempo simulado. Se cambió el plan inicial
  (`recordar(texto, quien)`) por un interlocutor fijo: un asistente sabe con
  quién habla.
- **Herramientas** (0.3.0): `herramienta nombre { cmd, permiso, tiempo,
  descripcion }` y `usar(nombre [, args])` (nativas 51–52). Lista blanca, sin
  shell (`execvp` con argumentos sueltos: `;` o `$(…)` llegan literales),
  confirmación por `/dev/tty` por defecto (sin terminal se deniega), límite de
  tiempo y CPU, salida recortada a 64 KB y rastro en `audit_log`. Un script del
  sandbox no puede usarlas.
- **Módulos** (0.4.0): `import nombre` busca `nombre.soma` junto al programa y en
  `lib/`; un solo espacio de nombres, una carga por módulo, ciclos como error y
  errores con fichero (`error VM aprende.soma l12:c5`). `lib/aprende.soma` es la
  red del diálogo que aprende (§27) sacada tal cual.
- **El asistente** (0.4.0): aprende respuestas con `no: …`; una palabra `!x` de la
  respuesta es una acción (`!hora`, `!fecha`, `!espacio` por herramientas,
  `!nombre` de la persona, `!tu` el interlocutor, `!hoy` sus recuerdos del día).
  Con una sola lección contesta lo único que sabe; con varias, la red deduce qué
  acción va con frases que no se le enseñaron así. Opcionalmente escucha y habla.

### 30.1 Planes

Una respuesta con `;` es un plan (`no: hola !tu ; que hora es`). Al cumplirlo,
cada paso que la red **conoce** (todas sus palabras tienen neurona; comprobarlo
no crea ninguna) y no lleva acción se pasa por la red como una frase, y puede
ser otro plan; el resto se dice. Sin bucles: un paso igual a su objetivo se
dice, un plan no se expande dentro de sí mismo y hay como mucho 5 niveles.

El cambio que lo hace generalizar está en `lib/aprende`: la posición de cada
palabra de la respuesta cuenta **dentro de su paso** (`ranura(paso, k)`), no
desde el principio. Así el objeto de «echa te» y el de «compra te» caen en la
misma ranura aunque los pasos anteriores tengan largos distintos. Las respuestas
sin `;` conservan su numeración, y la suite entera pasó sin tocar nada.

Medida (`benchmarks/bench_planes.py`): 4 verbos × 4 objetos, 8 planes enseñados
en 3 rondas corrigiendo solo los fallos, se piden enteros los 8 nunca vistos;
12 semillas nuevas (110–121).

| Representación | Vistos | Nunca vistos (media) | Mínimo |
|---|---|---|---|
| Posición dentro del paso | 100 % | **76 %** | 50 % |
| Posición absoluta (antes) | — | 9 % | — |
| Azar | — | 6 % | — |

Lo que falla es casi siempre el último paso cuando en ese sitio unos verbos
ponen el objeto («seca X», «dame X») y otros una palabra fija («sirve la taza»,
«cierra»): esa interacción verbo×objeto no la deduce.

### 30.2 Buscar el plan y comprobar cada paso (2026-12-18)

Lo de §30.1 dice en cada posición la palabra que más dispara, y para una meta
nueva un paso puede salir mal («lava arroz» → `… ; seca leche`). `responder(sec)`
(en `lib/aprende`, escrito en Soma) comprueba la respuesta **con lo que la red
aprendió** antes de darla, y si hace falta busca otra entre lo que la red vota:

1. **Impulsores.** Para cada neurona de respuesta, las entradas con más peso hacia
   ella (`conexion`/`peso`; empate a 0.02). Tras unas lecciones, a «red» la impulsa
   «rojo»; a «seca», «lava»; a «leche», «leche».
2. **Moldes.** Cada paso enseñado, con, por palabra, el sitio de su frase de donde
   venía su impulso (o el suyo, si es una copia de la frase). Sin impulso, fija.
3. **Papeles.** Cada palabra aprendida en cada posición, con sus sitios de impulso
   y el largo de su paso.
4. Un paso **vale** si sigue un molde: fijas iguales; donde el molde copiaba, la
   palabra de ahora en ese sitio; en los demás sitios, una palabra impulsada por la
   palabra de ahora de ese sitio y aprendida en el mismo papel («red cat» para
   «gato rojo», como «red dog» para «perro rojo»).
5. Si algún paso de lo más votado no vale, **busca** paso a paso: cada molde
   rellenado con lo más votado que vale es un candidato, y gana el de más votos
   en media (contando el `;` o el final). Una copia que aún no tiene neurona en esa
   posición cuenta con los votos de la palabra del molde. Si nada vale, devuelve
   lo más votado marcado como no comprobado.

La red propone y lo aprendido comprueba: nada sale de fuera de lo que la red vota
ni de reglas escritas para el dominio. El asistente comprueba además que cada paso
**salió bien** antes del siguiente: si una acción falla, lo dice y para el plan.

Medida con `bench_planes.py` y semillas nuevas que no se usaron para ajustar:

| | 4×4 (300–311) | 6×6 (300–303) |
|---|---|---|
| Sin comprobar (§30.1) | 66 % (mín. 38) | 68 % (mín. 67) |
| **Con `responder`** | **99 %** (mín. 88) | **100 %** |

Lo anterior no empeora: combinaciones nunca vistas (`bench_dialogo_combina.py`,
4×4, 8 semillas) y orden (`bench_dialogo_orden.py`, 3 parejas) siguen al 100 %.

Probado por partes: copiar desde el sitio, sin más, solo subía de 69 % a 78 %; sin
papeles, un molde como «hierve agua» (dos palabras impulsadas por el verbo) daba
por buena «seca leche» y a 6×6 no cambiaba nada; usando el sitio del impulso en
vez del propio en las copias salía «seca lava».

Límite: solo arma pasos con la forma de alguno enseñado, y puede mezclar dos
moldes del mismo largo cuyas palabras tienen el mismo papel («pesa te» →
`lee te peso`, de `pon te encima` y `lee el peso`).

Pendiente: probar el asistente con voz real por micrófono.

Suite: `make test` verde (189 tests), también con ASan/UBSan.

## 31. Actualización: lo del asistente, escrito en Soma (2026-12-18)

Soma es un lenguaje para neurociencia e ingeniería de IA: con él se construye
una IA, pero el lenguaje no es un asistente. Por decisión del usuario, todo lo
que en §30 era propio de un asistente y estaba dentro del lenguaje (parser y VM)
pasó a **bibliotecas escritas en Soma**, y en el runtime quedaron solo
primitivas generales, útiles igual para un experimento o para otra IA:

| Antes (en el lenguaje) | Primitiva general que queda | Biblioteca en Soma |
|---|---|---|
| `persona { … }`, `persona(clave)` | `configurar_voz(voz, velocidad, tono)` | `lib/persona.soma`: `ser`, `persona` |
| `herramienta x { … }`, `usar` | `proceso(cmd, args, permiso, tiempo, descripcion)` | `lib/herramientas.soma`: `herramienta`, `usar` |
| `interlocutor`, `recuerdos`, `quien_dijo`, `cuando` | `fuente`, `recuerdos_de(fuente, desde, hasta)`, `fuente_de`, `fecha_de`, `fecha_local` | `lib/episodica.soma` |

- La **fuente** de un recuerdo generaliza al interlocutor: puede ser una persona,
  un sensor o un experimento (en neurociencia, *source memory*). Se guarda en la
  misma columna `engrams.quien`, así que las bases de datos de antes siguen
  valiendo.
- Las protecciones de los procesos siguen en el runtime, donde un programa no
  puede saltárselas: sin shell, confirmación por la terminal (no por la entrada
  del programa), tiempo y CPU limitados, salida recortada a 64 KB, rastro en
  `audit_log` y prohibido en el sandbox. La lista blanca es código Soma.
- Los periodos de la memoria episódica («hoy», «ayer», «semana», «mes») se
  calculan en Soma con `fecha_local`; «semana» es ahora desde hace 7 días
  naturales (antes, 7 × 24 h).
- Los bloques viejos dan un error que dice qué `import` usar.
- `examples/asistente.soma` y las demos importan las bibliotecas y se comportan
  igual que antes (mismos tests de conducta).

También en esta etapa: argumentos por nombre en las funciones (`f(1, c = 5)`).

Suite: `make test` verde (191 tests), también con ASan/UBSan.

## 32. Actualización: aprender a escala y consolidar al dormir (2026-12-18)

Para que una IA hecha en Soma mejore con cada conversación tiene que poder
aprender cientos de frases sin hacer esperar a quien le habla. Medido con
`benchmarks/bench_escala.py` (frases de 2-3 palabras de un vocabulario
compartido, 2 rondas corrigiendo solo los fallos): con 16 frases, la última
lección tardaba 10 s y la conversación 116 s; con 32 ya no era usable.

**Dónde se iba el tiempo.** El 95 % era simular la red (`vm_do_tick`), no
interpretar Soma: en cada paso de 0,1 ms la VM recorría todas las sinapsis
(para ver si estaban quietas y para decaer su traza de elegibilidad), aunque en
cada momento disparan muy pocas neuronas. Y cada lección nueva repasaba todas
las anteriores.

**Lo que se hizo.**

1. *Vía rápida del modo recompensa* (`vm_tick_reward`): solo se calculan las
   sinapsis vivas (las que conducen tras un spike), las trazas se decaen al
   usarse, la plasticidad se aplica por vecinos de las neuronas que disparan, y
   lo que ya no cuenta se apaga (conductancia < 10⁻¹², LIF a menos de 10⁻⁹ mV
   del reposo). Mismos pesos y spikes que la vía general en el test. Los modos
   0–2 no cambian: deben coincidir con la vía C.
2. *Aprender despierta, consolidar al dormir* (en `lib/aprende.soma`, código
   Soma): despierta, cada corrección se aprende al momento y se repasa lo que
   pudo estropear con un presupuesto fijo de esfuerzo; `dormir()` repite todo lo
   aprendido intercalado hasta que nada necesita corrección y poda las
   conexiones inertes. Es la idea de la consolidación por *replay* durante el
   sueño (§5.5 de la tesis).

| Frases | Conversación | Examen despierta | Dormir | Examen tras dormir |
|---|---|---|---|---|
| 16 | 12 s (antes 116 s) | 95 % | 4 s | 97 % |
| 32 | 48 s | 95 % | 23 s | 95 % |
| 64 | 166 s | 87 % | 95 s | 89 % |

La deducción no cambia: combinaciones nunca vistas 100 %, orden 100 %, planes
nunca vistos 98 % (4×4) y 100 % (6×6), con y sin dormir.

**Descartado, con medidas.** Conectar cada palabra solo con las respuestas con
las que apareció hacía la conversación de 16 frases 30 veces más rápida, pero la
deducción caía al 39–40 %: deducir «red cat» exige que la red aprenda también
lo que *no* va junto («rojo» no lleva a «dog»), y eso vive en las conexiones
que el aprendizaje debilita. Una red que aprende de pocas interacciones
necesita conectividad densa y actividad dispersa, no al revés. Repasar en cadena
lo que comparte palabras con lo corregido se extendía a casi todo (4 veces más
lento). Consolidar solo al dormir, sin repaso despierta, era aún más rápido,
pero despierta olvidaba (70 % con 64 frases).

**Límite que queda.** Con 64 frases acierta el 89 % tras dormir: ya no es la
velocidad sino la capacidad de la representación (margen de spikes, palabras
por posición). Es lo siguiente a estudiar en esta línea.

Suite: `make test` verde (193 tests), también con ASan/UBSan.

## 33. Actualización: huecos del lenguaje (2026-12-18)

Lo que faltaba de la gramática del Apéndice A para escribir programas grandes:

- **`nulo`**: «ningún valor», distinto de 0 y de `""`. Es falso en una condición,
  solo es igual a sí mismo, puede ir en listas, diccionarios y como valor por
  defecto de un parámetro, y operar con él es un error que lo dice. En la VM es
  otra etiqueta NaN (como textos y colecciones) y el opcode `PUSH_NULL`.
- **Acceso con punto**: `x.campo` es `x["campo"]`, también para asignar y
  encadenado (`p.pos.x = 1`).
- **`import módulo como alias`**: el módulo tiene su propio espacio de nombres
  (`ap.ensenar(...)`); dos alias del mismo módulo son dos copias con su propio
  estado. Sin `como`, todo sigue como antes (un solo espacio de nombres).
- **Listas y diccionarios en la memoria**: `a_json(valor)` y `de_json(texto)`
  convierten cualquier valor en texto JSON y de vuelta (números exactos, `nulo`
  ↔ `null`), así que se recuerdan con la memoria de textos que ya existía.
- **`quitar` en diccionarios grandes**: ya no rehace el índice hash (borrado con
  desplazamiento del sondeo lineal): con 20 000 claves, de 7,3 s a 1,9 s, con un
  test aleatorio que lo compara con un diccionario de Python.

Suite: `make test` verde (202 tests), también con ASan/UBSan.

## 34. Actualización: chat básico, uso y apuntes en JSON (2026-12-18)

**Test de chat básico** (`TestChatBasico`): a una red recién creada se le
enseñan cinco frases de charla corrigiéndola («hola» → «hola, ¿qué tal?»,
«como te llamas» → «me llamo soma»…). Contesta bien despierta y tras dormir,
deduce «hola soma» → «hola, ¿qué tal?», y en otra sesión con la misma base de
datos lo recuerda todo. Es la comprobación mínima de que una red escrita en Soma
aprende a hablar por chat de las interacciones, sin entrenamiento previo.

Límite que el test deja a la vista: con palabras de más que también aparecen en
otras lecciones se equivoca («dime que haces» → «me llamo soma»). La red cuenta
palabras y posiciones, pero no sabe cuál es la palabra importante de la frase.
Es el siguiente problema de representación.

**Lo que se usa, primero al dormir.** Cada pregunta a una frase enseñada cuenta
un uso; al dormir se repasa primero lo pendiente y después de lo más usado a lo
menos, y los usos se reducen a la mitad (cuenta lo reciente). Se probó además
practicar lo usado hasta un margen mayor (`benchmarks/bench_uso.py`: 24 frases,
6 preguntadas a menudo, 24 de interferencia, dos noches, semillas 40–47):

| Margen extra por uso | Usadas | No usadas | Dormir (16 frases) |
|---|---|---|---|
| ninguno | 92 % | 94 % | 4 s |
| hasta 4 | 90 % | 94 % | 7 s |
| hasta 10 | 94 % | 97 % | — |

No aparece un efecto propio de lo usado (las dos columnas se mueven juntas) y el
sueño se alarga, así que el margen extra queda como ajuste (`MAS_POR_USO`, 0 por
defecto). Verlo de verdad pediría un experimento de muchas noches.

**Apuntes en JSON.** Lo que la red necesita para seguir otro día (palabras,
posiciones, lecciones, usos) se guarda como «nombres» + tabulador + JSON
(`a_json`); los apuntes del formato anterior se siguen leyendo.

Suite: `make test` verde (204 tests), también con ASan/UBSan.

