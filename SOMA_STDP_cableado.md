# Soma — STDP cableado en el par chemical

**Proyecto:** Soma — `/home/rocko/Escritorio/PROYECTOS/PERSONAL/Soma`
**Fecha:** 2026-12-15
**Continuación de:** `SOMA_frontend_soma_run_y_retardo_chemical.md`

## El problema (tres capas)

1. **STDP no estaba conectado:** `chemical_stdp()` existía en `synapse.c` pero
   no tenía ni una llamada en todo el runtime. El peso `w` jamás cambiaba.
2. **Signos invertidos:** la función deprimía con emparejamiento causal
   (pre antes que post) y potenciaba con el anticausal, al revés del STDP
   pairwise clásico (Bi & Poo): lo que ocurre justo antes y predice el spike
   postsináptico se refuerza.
3. **El peso no mandaba en nada:** `chemical_conductance_ns()` usaba siempre
   el `conductance` constante de configuración; aunque `w` cambiara, la
   simulación no se enteraba.

## Diseño aplicado

- **Signos corregidos** en `chemical_stdp()`: causal (`dt = t_post − t_pre > 0`)
  → `w += A_plus·exp(−dt/tau_plus)`; anticausal (`dt < 0`) →
  `w −= A_minus·exp(dt/tau_minus)`; simultáneos (`dt = 0`) → sin cambio.
  Límites duros `[w_min, w_max] = [0.001, 1.0]` se conservan.
- **El peso escala la conductancia:** `chemical_conductance_ns()` multiplica
  por `w / 0.5`. Con el peso inicial (0.5) el factor es 1, así que el
  comportamiento previo se conserva hasta que hay emparejamientos.
- **Cableado pairwise online** en la rama chemical de `sim_run_pair_ex`
  (`sim.c`): cada spike se empareja con el **último** spike del otro lado
  (registrados en `last_pre_spike`/`last_post_spike`); el emparejamiento se
  aplica **antes** de actualizar esos últimos tiempos, para no emparejar un
  spike consigo mismo cuando pre y post coinciden en el mismo paso.
- **Observable:** `PairResult.chem_weight` expone el peso final (en basic, 0).

## Tests (todos en `make test`)

- **Unidad** (`test_chemical_stdp_signs_bounds_scale`):
  causal sube exactamente `A_plus·exp(−5/20)`; anticausal baja
  `A_minus·exp(−5/30)`; simultáneos no cambian; 2000 repeticiones saturan en
  ambos límites; el pico de conductancia escala con `w/0.5`
  (w=1.0 → 2000 nS, w=0.25 → 500 nS con conductance base 1000).
- **Bucle del par:** con parámetros del test chemical (conductance 1000),
  `chem_weight` final satura en el máximo 1.0 (dominio causal: el post
  dispara tras cada pulso pre); en basic, `chem_weight == 0`.
- **CLI:** las sumas `--spikes` del par chemical por defecto pasan de
  `4,18` a `4,20` — el aprendizaje se nota en el conteo, no solo en `w`.
- ASan/UBSan limpios; suite completa (C + CLI + 17 de frontend) verde.

## Efecto medido (par chemical, delay=5, dt=0.1)

| Parámetros | Antes | Con STDP |
|---|---|---|
| Por defecto (conductance 50, tau_decay 5) | pre 4, post 18, w=0.5 fijo | pre 4, **post 20, w=0.598** |
| Test C / laboratorio (conductance 1000, tau_decay 10) | pre 4, post 520, w=0.5 fijo | pre 4, post 673, **w=1.0 (saturado)** |

El primer spike post no cambia (24.6 ms en ambos casos): el STDP actúa
después del primer emparejamiento, como debe ser. El caso de conductance
1000 está en régimen de saturación de la neurona (pulso extremo) y se
incluye solo como referencia; el ejemplo 4 del frontend usa 50 nS.

## Pendiente (sigue siendo M5)

La capa **network** no existe todavía: STDP está cableado y probado en el
par, pero no hay simulación de redes (>2 neuronas) ni benchmark de
1000 neuronas sobre este repo. `network` se parsea en el frontend y el
codegen lo rechaza explícitamente hasta entonces.
