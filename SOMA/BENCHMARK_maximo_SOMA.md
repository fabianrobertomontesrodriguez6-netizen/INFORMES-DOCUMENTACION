# Soma — Benchmark a máxima potencia en esta PC

**Fecha:** 2026-12-15 (mediciones en fresco, misma sesión)
**Equipo:** Intel Core i5-2430M (Sandy Bridge móvil, 2 núcleos / 4 hilos,
2.40 GHz base, 3.0 GHz turbo máx, 3 MiB L3), **7.6 GiB RAM**, SSD TEAM
238 GB, kernel Linux 7.0.0-44, gcc 13.3, governor `schedutil`.
Python 3.12 con NumPy 2.5.5, PyTorch 2.15.0+cpu, Brian2 2.10.1 y
NEURON 9.0.2 (venv aislado). El motor de Soma es **monohilo**: usa 1 de
los 4 hilos; las cifras de un núcleo son las que mandan.

## 1. Kernel neuronal (sin sinapsis, mismo trabajo)

`benchmarks/bench_compare.py` — 10⁴ pasos de dt=0.1 ms, CPU:

| N | Soma | NumPy | PyTorch |
|---|---|---|---|
| 1000 | **71.6M** neurona-pasos/s | 42.6M | 12.2M |
| 5000 | 63.2M | **131.4M** | 40.1M |
| 10000 | 55.4M | **175.2M** | 55.3M |

Soma gana a N=1000 y empata a 10000 con PyTorch; NumPy domina desde
5000 por vectorización. El techo de 1 núcleo en este CPU para el
kernel LIF está en ~55–70M neurona-pasos/s (incluye generación
O(N²) y salida a fichero en el tiempo de Soma).

## 2. Red esparsa tick-driven (chemical + STDP)

`make bench` (conductance=2, driven-frac=0.05, dt=0.1):

| N | Sinapsis | neurona-pasos/s (CPU) | sinapsis-pasos/s |
|---|---|---|---|
| 100 | 82 | 59.0M | 48.4M |
| 1000 | 10 185 | 13.0M | 132.3M |
| 5000 | 50 078 | 6.2M | 62.2M |

Escenario balanceado calibrado (N=1000, 1 s biológico): 4.5M
neurona-pasos/s; régimen: 13.9 Hz, CV-ISI 0.82, sync 4.2, 962/1000
activas (el preset cortical de los informes).

## 3. Presupuesto de tick H3 (N=10000, 10⁴ pasos)

`benchmarks/bench_tick.py`:

| Régimen | ms/paso | Objetivo <1 ms |
|---|---|---|
| Sin sinapsis | 0.186 | ✅ cumple |
| ~10⁵ sinapsis, esparso | 1.59 | ❌ tick |
| ~10⁵ sinapsis, tormenta | 21.0 | ❌ |

Con el kernel de eventos (`bench_event.py`, misma red esparsa de
~10⁵ sinapsis, 200 ms biológicos): tick 3.80 s CPU / 4792 spikes
frente a eventos 1.76 s CPU / 4783 spikes (**×2.16**, conteos a
0.2%). Restando la generación (~0.5 s en ambos), el equivalente por
paso baja de ~1.65 a ~0.63 ms. En tormenta densa el tick gana (el
modo eventos paga O(grado) por entrega): el reparto por régimen es
el comportamiento esperado de ambos kernels.

## 4. Escala máxima: 100k y 200k neuronas

`benchmarks/bench_100k.py` (N=100000, p=0.0001, E≈10⁶, esparso):

- Duraciones 100/200 ms: wall 64.9 s / 82.3 s (la **generación
  O(N²) ≈ 49 s de CPU** domina y es igual en ambas).
- **Marginal por paso (por diferencia): 17.45 ms/paso**, 5.7M
  neuronas-paso/s, 57.3M sinapsis-paso/s. El barrido de ~10⁶
  sinapsis por tick es el coste dominante a esta escala.

Sonda de techo (`/usr/bin/time -v`, N=200000, p=0.000025,
E=1 000 138, duración 10 ms):

- Wall **3:12.8 min** (generación de 4×10¹⁰ pares), RSS máximo
  **221 088 KB (~216 MB)**, 783 spikes. La generación escala
  cuadráticamente casi exacta (49 s → 193 s al duplicar N): la RAM
  no es el muro a esta escala; el tiempo de generación sí.

Extrapolación de generación (a ~4.9 ns/par medidos):

| N | Pares | Generación |
|---|---|---|
| 100k | 10¹⁰ | ~49 s (medido) |
| 200k | 4×10¹⁰ | ~193 s (medido) |
| 400k | 1.6×10¹¹ | ~13 min (extrap.) |
| 1M | 10¹² | ~82 min (extrap.) |

Memoria: ~140 B/neurona de estado + ~190 B/sinapsis (CSR +
`ChemicalSynapse`). Con E≈10⁷ sinapsis ≈ 2 GB: cabe en los
7.6 GiB. El techo práctico de esta PC para una corrida completa es
**200k–400k neuronas** con ~10⁶–10⁷ sinapsis esparsas, limitado
por el tiempo de generación y el barrido por tick, no por la RAM.

**Cuarto de cerebro humano (pedido expreso): inviable por órdenes
de magnitud.** Un cuarto de 86×10⁹ neuronas = 2.15×10¹⁰ neuronas:
generación O(N²) ≈ 2.3×10²⁰ pares (~70 000 años a 4.9 ns/par),
memoria de estado ≈ 3 TB (solo neuronas) y sinapsis tipo cerebro
(~2.5×10¹³) ≈ 4.8 PB. Ni con generación O(E) ni con 400× de RAM
entraría en esta máquina.

## 5. Potencia sostenida (los 4 hilos a fondo, 60 s)

Cuatro procesos `soma_sim` de generación a N=200k en paralelo,
muestreando temperatura (zona térmica 0) y frecuencia por núcleo:

- Temperatura: 59 °C al arrancar → **89 °C a los 5 s → pico 94 °C**,
  estabilizada en 92–94 °C durante el minuto.
- Frecuencia: **2793 MHz sostenidos en los 4 hilos** casi todo el
  minuto (turbo de 4 hilos de este i5-2430M), con dos inmersiones
  breves a 2.3–2.5 GHz (~20 s y al final).
- Sin colapso térmico en 60 s: el disipador satura (94 °C) pero el
  reloj se mantiene; en sesiones largas de horas cabe esperar
  medias más bajas por throttling parcial.

## 6. Recuperación en memoria (VM/SQLite)

`benchmarks/bench_recovery_inprocess.py` (10⁴ engramas, 31
consultas selectivas, misma VM abierta): **p50 5.4–5.8 ms,
p95 7.0–14.0 ms** según la corrida de la medición (dos corridas el
mismo día), dentro del objetivo < 50 ms de §5.7. Como proceso
completo (arranque + apertura) se mueve en 44–122 ms: el coste es
abrir la BD, no consultar.

## 7. Validaciones cruzadas (corrección, no potencia)

- Brian2 2.10.1: primer spike LIF a 18.2 ms vs 18.3 ms de Soma.
- NEURON 9.0.2: v(10 ms) −60.168 vs −60.144 mV (Δ=0.023 mV);
  cruce de −55 mV a 18.350 vs 18.300 ms (Δ=0.05 ms).

## Lectura

Esta PC (i5-2430M de 2011, 1 núcleo para el motor) entrega
~55–70M neurona-pasos/s sin sinapsis y ~6M con red esparsa de
5k neuronas; escala a 200k neuronas con ~10⁶ sinapsis en minutos,
con la generación O(N²) como muro principal y el tick como muro de
presupuesto (1.59 ms/paso a 10⁵ sinapsis, que el kernel de eventos
baja a ~0.63 ms/paso-equivalente en esparso). Los cuellos, por
orden a escala grande: (1) generación cuadrática de conectividad,
(2) barrido de sinapsis por tick, (3) temperatura (94 °C sostenidos
a 2.79 GHz en los 4 hilos). Nada de esto limita el uso científico
previsto (redes de 10³–10⁵ neuronas); el cuarto de cerebro queda a
unas 5–6 órdenes de magnitud, fuera del alcance de cualquier PC
única comparable.

## 8. Actualización: generador O(E) (salto geométrico)

La generación `random`/`spatial`/`layered` ya no barre los N² pares:
por fila salta geométricamente entre candidatos (spatial con
envolvente + thinning exacto; layered solo visita el bloque de la
capa siguiente). Misma distribución, distinto consumo de RNG (las
semillas cambian de realización; el espejo VM replica el algoritmo
y la equivalencia C↔VM sigue fijada por tests).

| Escala | Antes O(N²) | Ahora O(E) |
|---|---|---|
| 100k neuronas, E≈10⁶ (duración 1 ms) | ~49 s de generación | **0.42 s wall total** |
| 200k neuronas, E≈10⁶ (duración 10 ms) | 192.8 s wall, RSS 216 MB | **1.94 s wall**, RSS 221 MB |
| Marginal por paso a 100k/E≈10⁶ | 17.45 ms/paso | 17.76 ms/paso (sin cambio) |

Consecuencias para el techo de esta PC:

- La generación deja de ser el muro: 1M de neuronas con E=10⁷
  (p=10⁻⁵) serían ~10⁷ saltos geométricos (≲1 s) + 10⁶ filas.
- El nuevo muro a escala grande es la **simulación**: el tick a
  10⁶ sinapsis cuesta ~17.8 ms/paso; a 10⁷ sinapsis, ~180 ms/paso
  extrapolado (~3 min por segundo biológico). La RAM acompaña:
  ~190 B/sinapsis → 10⁷ sinapsis ≈ 2 GB de los 7.6 GiB.
- El cuarto de cerebro sigue inviable, ahora por memoria y por
  tiempo de simulación (no por generación): solo el estado
  neuronal serían ~3 TB y el barrido por paso, inconmensurable.
  Generar su conectividad esparsa tipo cerebro (2.5×10¹³ sinapsis)
  costaría ~5 PB de memoria de sinapsis.
