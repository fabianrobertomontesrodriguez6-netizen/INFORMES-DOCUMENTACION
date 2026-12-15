# Soma — Capa network y benchmark 1000 neuronas (M5)

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_STDP_cableado.md`

## Qué se implementó

### Runtime (`src/runtime/sim.h`, `sim.c`)

- `NetworkConfig` / `NetworkResult` y `sim_run_network(out, cfg, result)`:
  red recurrente de neuronas LIF con conectividad aleatoria **reproducible**
  (RNG xorshift64* por semilla, sin autoconexiones), sinapsis basic o
  chemical con retardo, y —en chemical— **STDP pairwise por sinapsis**
  (cada spike se empareja con el último del otro lado vía adyacencia CSR).
- Salida siempre por eventos: `time_ms,neuron` (una fila por spike).
- Parámetros: `n_neurons`, `duration_ms`, `dt_ms`, `i_ext_pa`,
  `driven_fraction` (fracción que recibe la corriente externa; el resto
  solo recibe sinapsis), `delay_ms`, `conductance_ns`, `reversal_mv`,
  `tau_rise_ms`/`tau_decay_ms`, `connect_prob`, `seed`, `synapse_kind`.
- Validación completa (n>0, prob/driven-frac en [0,1], taus chemical,
  kind válido) y liberación de memoria en todos los caminos.

### CLI (`src/runtime/main.c`)

Comando **`soma_sim network`** con opciones `--n`, `--p`, `--seed`,
`--driven-frac`, `--kind basic|chemical`, `--duration`, `--dt`, `--i-ext`,
`--delay`, `--conductance`, `--reversal`, `--tau-rise`, `--tau-decay`,
`--out` (`--spikes` se acepta por compatibilidad; la red siempre escribe
eventos). Resumen: `network: N neuronas, E sinapsis, S spikes ...`.

### Optimizaciones aplicadas tras medir

El primer benchmark destapó dos costes dominantes, corregidos sin cambiar
los resultados (salida byte a byte idéntica en el caso de control):

1. `chemical_current_pa()` recalculaba `exp/log` del pico de normalización
   **en cada llamada** (sinapsis × paso). Ahora el pico se calcula una vez
   (`chemical_normalization_peak` / `chemical_current_pa_peak`) y los
   factores de decaimiento `exp(−dt/tau)` se precomputan por corrida.
2. STDP/schedule escaneaban **todas** las sinapsis en cada paso con spikes.
   Ahora usan adyacencia CSR (salientes en el orden de generación,
   entrantes construidas al inicio): el trabajo pasa a
   O(spikes × grado), en dos fases para preservar el orden
   causal→anticausal por sinapsis. Las sinapsis nunca activadas
   (`g == g_rise == 0` y sin pendientes) se saltan en el bucle de corrientes.

Se probó además `setvbuf` de 1 MB en sesiones anteriores: sin ganancia
concluyente; no se aplicó.

### Frontend

El codegen de `soma run` ahora soporta el bloque `network { ... }`
(neuronas LIF, ≤1 sinapsis plantilla): genera una llamada a
`sim_run_network`. Detalles: semilla y probabilidad por defecto del runtime
(prob=0.01; redes de ≤10 neuronas totalmente conectadas salvo
`connect_prob` explícito); `i_ext` uniforme = el de la primera neurona
declarada. El ejemplo 5 quedó con `i_ext: 250pA` en sus 3 neuronas.

## Benchmark (`benchmarks/bench_network.py`, `make bench`)

Régimen de actividad esparsa (conductance=2 nS, driven-frac=0.05, dt=0.1,
chemical+STDP), que mide el coste del motor sin tormenta síncrona.
Se reporta **tiempo de CPU del proceso** (`getrusage` RUSAGE_CHILDREN),
inmune a la carga de la máquina (la sesión se midió con load ~11 por
Firefox/Zed del usuario en segundo plano: el wall-clock fluctuó entre
corridas y el de CPU no).

| N | Sinapsis | Duración bio | CPU | Neuronas-pasos/s | Sinapsis-pasos/s |
|---|---|---|---|---|---|
| 100 | 82 | 1000 ms | 0.013 s | 78.5 M | 64.4 M |
| **1000** | **10185** | **1000 ms** | **0.636 s** | **15.7 M** | **160.0 M** |
| 5000 | 50078 | 1000 ms | 7.857 s | 6.4 M | 63.7 M |

La meta de Fase 4 (1000 neuronas × 1 s biológico en <10 s) se cumple con
margen (0.64 s de CPU) en este régimen.

**Advertencia de régimen:** con los valores por defecto (todas las neuronas
conducidas a 250 pA, conductance 50 nS, red exclusivamente excitatoria) la
red entra en tormenta síncrona: 8.1M spikes en 1 s biológico, 120 MB de
salida y ~12 s. Es un régimen patológico del modelo (sin inhibición), no el
rendimiento del motor; el benchmark del repo usa por eso el régimen esparso
y este caso queda documentado para no volver a tomarlo como referencia.

## Tests

- **C (`test_network_modes`):** reproducibilidad por semilla (mismo
  `n_synapses` y `total_spikes` en dos corridas), formato de eventos
  (veces no decrecientes, ids en rango, filas == `total_spikes`), basic con
  igual conectividad, red sin conducir ni conectar (solo cabecera),
  configs inválidas → −1.
- **CLI:** el resumen con semilla 1 fija el conteo de sinapsis (960 para
  N=100, p=0.1); id en rango y tiempos monótonos; `--p` fuera de rango y
  opción desconocida → rc=2.
- **Frontend:** `soma run` del ejemplo 5 ejecuta la red (3 neuronas,
  6 sinapsis) y escribe eventos con ids 0..2.
- ASan/UBSan limpios (tests C + red chemical y basic por CLI).
- `make demo` incluye una red pequeña (N=100).

Todo verde en `make test` (C + CLI + 17 tests de frontend).

## Pending

- Sinapsis inhibidoras / balance excitación-inhibición (hoy todo es
  excitatorio; de ahí la tormenta en el régimen por defecto).
- Parámetros LIF por neurona en red/par (hoy defaults del runtime).
- Benchmark comparativo contra NumPy/PyTorch en el repo.
