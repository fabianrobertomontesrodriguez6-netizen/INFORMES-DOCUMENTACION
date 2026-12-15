# Soma — Sinapsis inhibidoras y balance excitación/inhibición

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_red_network_y_benchmark_M5.md`

## Mecanismo implementado

Hasta este trabajo, todas las sinapsis de la red eran excitatorias
(reversal 0 mV): la tormenta síncrona del régimen por defecto era en parte
eso. Ahora la red admite dos poblaciones:

- `inhibitory_fraction` (defecto 0.2): fracción de neuronas inhibidoras.
  Se reparten **uniformemente por índice** (reparto por pasos, sin tocar el
  RNG de conectividad: el número de sinapsis por semilla no cambia).
- Las sinapsis que salen de una inhibidora usan
  `inhibitory_reversal_mv` (defecto −80 mV, tipo GABA) y
  `inhibitory_conductance_ns` (defecto 50 nS, independiente de la
  conductancia excitatora).
- CLI: `--inhibitory-frac`, `--inhibitory-reversal`,
  `--inhibitory-conductance`. Frontend: mismos nombres como parámetros de
  `synapse` en el `.soma` (lexer + parser + codegen los propagan).
- En el par (`two`) la inhibición ya existía vía `--reversal`: con −80 mV el
  post nunca dispara (0 spikes), contra 20 con reversal 0 (mismos
  parámetros). Hay test CLI de regresión para esto.

Validación: fracción fuera de [0,1] o conductancia inhibidora negativa →
error (CLI rc=2 / API −1, con test).

## Artefacto detectado y corregido durante el trabajo

La primera asignación (primeras N neuronas inhibidoras) producía un
resultado espectacular y **falso**: como las neuronas conducidas también
eran las primeras, de golpe eran inhibidoras, así que la población
conducida solo inhibía y la actividad no se propagaba (2515 spikes).
Con el reparto uniforme ese artefacto desaparece y el efecto real de la
inhibición se mide abajo. Queda como lección: ojo con las convenciones
“primeras N” solapándose entre sí.

## Resultados medidos (red, chemical+STDP, semilla fija)

Régimen de tormenta (N=1000, p=0.01, conductance exc. 50 nS,
driven-frac=0.1, 200 ms biológicos):

| Configuración | Spikes |
|---|---|
| Sin inhibición | 1 456 262 |
| inh 0.2, cond. 50 | 1 360 783 (−7 %) |
| inh 0.2, cond. 150 | 1 313 370 (−10 %) |
| inh 0.2, cond. 300 | 1 212 668 (−17 %) |
| inh 0.5, cond. 150 | 857 308 (−41 %) |

Régimen de propagación (N=200, p=0.05, 100 ms, el del test C):

| Configuración | Spikes | Sinapsis |
|---|---|---|
| Sin inhibición | 126 154 | 1992 |
| inh 0.5, cond. 150 | 78 387 (−38 %) | 1992 (idénticas) |

### Por qué la inhibición a igual conductancia pesa poco

Cerca del reposo (−70 mV), la fuerza de arrastre inhibidora es
|−80 − (−70)| = 10 mV frente a 70 mV de la excitatora: por nS, una sinapsis
inhibidora resta ~7× menos corriente que lo que suma una excitadora.
Al depolarizarse la neurona (hacia −55 mV) la inhibidora gana peso
(25 vs 55 mV). El balance real depende del **producto
fracción × conductancia × fuerza de arrastre**, y en régimen de tormenta
saturada ninguna inhibición razonable compensa la excitación sincronizada:
hacen falta más fracción, más conductancia inhibidora, o ambos — como
muestra la tabla. El defecto (0.2 / 50 nS / −80 mV) es un punto de partida
documentado, no una garantía de estabilidad dinámica.

## Tests

- **C:** red balanceada vs solo-excitatoria a igual semilla/conectividad
  (mismo nº de sinapsis, estrictamente menos spikes), fracción inválida → −1.
- **CLI:** par inhibidor (post = 0 spikes); red sigue determinista.
- **Frontend:** parseo de `inhibitory_fraction/reversal/conductance`.
- ASan/UBSan limpios. Suite completa verde.

## Benchmark actualizado (`make bench`, CPU del proceso)

El script ahora fija `inhibitory-frac=0.2` con
`inhibitory-conductance=2` (simétrico a la excitadora de 2 nS del régimen
esparso): N=1000, 1 s biológico → **0.60 s CPU**, 2410 spikes
(el régimen esparso apenas cambia: la inhibición a esa escala no
recluta ni suprime en cascada).

## Pendiente derivado

- Régimen balanceado por defecto tipo cortical (tasas irregulares sin
  sincronía): requiere además heterogeneidad (corrientes/conductancias
  por neurona) y posiblemente inhibidoras más rápidas; no es un cambio de
  un parámetro.
