# Soma — Régimen balanceado heterogéneo (asíncrono-irregular)

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_balance_excitación_inhibicion.md` (red E/I), `SOMA_red_network_y_benchmark_M5.md`

## Qué faltaba para el régimen cortical-like

El trabajo anterior dejó la red con inhibición, pero todas las neuronas
eran idénticas y recibían la misma corriente: las conducidas disparaban
**al unísono** (volleys síncronos) y la red o bien estaba en silencio o en
tormenta. Un régimen asíncrono-irregular necesita además:

1. **Heterogeneidad por neurona/sinapsis** — `i_ext_spread` (0.5),
   `tau_spread` (0.3), `conductance_spread` (0.5) por defecto: cada neurona
   sortea su corriente y su `tau_m`, cada sinapsis su conductancia
   (±spread uniforme). Se usa un **RNG separado** del de conectividad, así
   la red por semilla (conteos de sinapsis fijados en tests) no cambia.
2. **Inhibición más rápida** — retardo inhibidor propio
   (`inhibitory_delay_ms`, defecto 2 ms frente a 5 excitadores),
   `inhibitory_tau_rise_ms` 0.3 e `inhibitory_tau_decay_ms` 3.0:
   la inhibición llega antes y dura menos por pulso.
3. **Drive cerca del umbral** — con heterogeneidad, un `i_ext` base de
   ~115 pA deja a unas neuronas tónicas y a otras subumbral oscilando por
   el bombardeo recurrente balanceado, en vez de imponer el ritmo a todos.

Todo ello es configurable por CLI (`--i-ext-spread`, `--tau-spread`,
`--conductance-spread`, `--inhibitory-delay`, `--inhibitory-tau-rise`,
`--inhibitory-tau-decay`) y por frontend (parámetros `inhibitory_*` de la
`synapse` en `.soma`, propagados al codegen).

## Exploración (métricas sobre el fichero de spikes)

Tasa media por neurona, CV mediano del ISI (irregularidad; ~1 = Poisson,
~0 = regular) y sincronía (máx. spikes en bin de 1 ms / media). N=1000,
p=0.01, semilla 1, salvo indicación.

| Régimen | Tasa | CV | Sync | Lectura |
|---|---|---|---|---|
| Tormenta por defecto (cond. 50, todo conducido) | ~7500 Hz | 0.37 | 1.3 | Saturación: el sync no se ve porque todos los bins están llenos |
| cond. 5, driven 0.1, inh 0.2/15 | 1662 Hz | 1.67 | 3.0 | Avalancha por ráfagas |
| cond. 1, driven 1.0, i150 | 54 Hz | 0.17 | 1.7 | Subcrítico: tónico regular |
| cond. 2, driven 1.0, i150 | 226 Hz | 0.98 | 4.7 | Supercrítico: irregular pero en ráfagas |
| **Preset: i115, cond. 1.5, inh 0.2/4.5, dur. 500 ms** | **84 Hz** | **0.90** | **3.5** | **Irregular, poco síncrono, 975/1000 activas** |

La transición es **nítida** (casi de fase): con i-ext 100 la red está
silenciosa (0 spikes), con 110 ya está en 79 Hz/CV 0.8. Entre medias no hay
un continuo suave: este modelo determinista sin ruido ni adaptación no
produce el régimen cortical de libro (1–20 Hz, CV~1) en un rango amplio de
parámetros; produce el borde crítico de arriba. Se documenta tal cual,
sin maquillar: el preset elegido trabaja al borde de la transición,
con tasas altas para este juguete porque el drive tónico heterogéneo
pone a buena parte de la población a disparar por sí misma.

### Control solo-excitador con el mismo preset (200 ms)

| | Spikes | Sinapsis |
|---|---|---|
| Solo excitadora | 94 539 | 10185 |
| Balanceada (inh 0.2 / 4.5 nS) | 19 748 | 10185 (idéntica) |

Misma red, misma semilla: la inhibición rápida y heterogénea reduce la
actividad ×4.8 en este punto de operación. Es el contraste que fija el
test C del preset (`test_network_balanced_preset`: mismas sinapsis,
balanceada estrictamente menor y por encima de 5000 spikes a 200 ms).

## Benchmark

`make bench` incluye ahora el escenario balanceado con métricas
(lectura del CSV de spikes en el propio script):

```
N=1000 E=10185 spikes=42151 cpu=0.801s | tasa=84.3Hz CV-ISI=0.90 sync=3.5 activas=975/1000
```

y mantiene las filas esparsas de throughput (N=1000: 0.65 s CPU,
ahora con heterogeneidad e inhibición simétrica activas).

## Tests

- C: heterogeneidad (conteos por neurona no uniformes a p=0),
  preset balanceado (sinapsis idénticas a solo-excitadora, menos spikes),
  fracción inhibidora inválida → −1.
- CLI: par inhibidor sigue a 0 spikes; red determinista por semilla intacta
  (la conectividad no depende del RNG de heterogeneidad).
- Frontend: parseo de `inhibitory_delay/tau_rise/tau_decay`.
- ASan/UBSan limpios; suite completa verde (18 tests de frontend).

## Pending honesto

- Tasas corticales bajas (1–20 Hz) con CV~1 sostenido: haría falta ruido
  de fondo y/o adaptación por spike en el modelo, fuera de este alcance.
- Parámetros LIF por neurona completos (hoy varían `tau_m` e `i_ext`;
  `v_thresh`/`v_rest`/`r_m` siguen siendo los del runtime).
