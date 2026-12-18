# Soma

## Un lenguaje interpretado para cuerpos neuronales persistentes con memoria relacional

**Anteproyecto de tesis** · Versión 0.1 · Diciembre 2026

**Autor:** [nombre] · **Director/a:** [nombre] · **Institución:** [institución]

| Ficha del proyecto | |
|---|---|
| Nombre de trabajo | **Soma** (decisión D1, renombrable) |
| Dominio | Lenguajes de programación, sistemas de memoria y neurocomputación |
| Implementación de referencia | Prototipo actual: frontend Python → C + runtime C11 (`soma_sim`). La VM de bytecode (§4.7) y la capa SQL (§5.3/§5.5) son diseño objetivo, aún no implementadas (ver §5.9) |
| Sustrato de memoria | SQLite + `sqlite-vec` (prototipo, diseño); PostgreSQL + pgvector (escala, diseño) |
| Extensión de archivos | `.soma` |
| Licencia provisional | Código MIT; especificación CC BY 4.0 |
| Estado | Anteproyecto: teoría y diseño completos; sustrato neuronal compilado implementado y medido (§5.9); VM de bytecode, memoria SQL y sandbox pendientes |

---

## Resumen

Este anteproyecto propone **Soma**, un lenguaje de programación interpretado cuyo dominio es la construcción de *cuerpos neuronales*: agentes computacionales cuya red neuronal, memoria y habilidades procedimentales persisten entre sesiones en una base de datos relacional. La tesis sostiene que la separación actual entre simuladores neuronales (Brian2, NEST, Nengo), arquitecturas cognitivas (Soar, ACT-R) y sistemas de memoria externa para modelos de lenguaje (RAG, MemGPT, bases vectoriales) impide estudiar de forma integrada el aprendizaje persistente. Soma unifica esos planos mediante tres decisiones: (i) un modelo formal en el que un cuerpo es un estado persistente $S_t = (W_t, M_t, C_t, \theta_t)$; (ii) un lenguaje de sintaxis familiar tipo Python con primitivas de primera clase para neuronas, sinapsis, recuerdos, scripts y sesiones; y (iii) una arquitectura de referencia cuyo sustrato es SQL en lugar de la memoria del proceso. Se desarrollan la teoría, el diseño del lenguaje, el esquema de datos con sus invariantes, la metodología de evaluación con métricas preregistradas, los riesgos técnicos y éticos, y un plan de trabajo de doce meses. El resultado esperado es una especificación completa, un prototipo y evidencia preliminar sobre retención, interferencia, olvido catastrófico y latencia.

**Palabras clave:** lenguajes de programación, cuerpos neuronales, memoria persistente, plasticidad sináptica, bases de datos relacionales, agentes.

## Abstract

This proposal introduces **Soma**, an interpreted programming language for building *neural bodies*: computational agents whose neural network, memory and procedural skills persist across sessions in a relational database. The thesis argues that today's separation between neural simulators (Brian2, NEST, Nengo), cognitive architectures (Soar, ACT-R) and external memory systems for language models (RAG, MemGPT, vector databases) prevents the integrated study of persistent learning. Soma unifies these planes through three decisions: (i) a formal model where a body is a persistent state $S_t = (W_t, M_t, C_t, \theta_t)$; (ii) a Python-like language with first-class primitives for neurons, synapses, memories, scripts and sessions; and (iii) a reference architecture whose substrate is SQL rather than process memory. The work develops the theory, the language design, the data schema and its invariants, an evaluation methodology with pre-registered metrics, technical and ethical risks, and a twelve-month work plan. Expected outcomes are a complete specification, a prototype, and preliminary evidence on retention, interference, catastrophic forgetting and latency.

**Keywords:** programming languages, neural bodies, persistent memory, synaptic plasticity, relational databases, agents.

---

## Índice

1. Introducción
2. Estado del arte
3. Marco teórico
4. Diseño del lenguaje Soma
5. Arquitectura de implementación
6. Metodología de evaluación
7. Contribuciones esperadas y discusión
8. Riesgos, limitaciones y ética
9. Plan de trabajo
10. Conclusiones

Apéndices: A. Gramática EBNF completa · B. Esquema SQL completo · C. Programa de ejemplo extendido · D. Glosario · E. Bibliografía · F. Matriz de trazabilidad · G. Registro de decisiones

---

# 1. Introducción

## 1.1 Motivación

Los sistemas de inteligencia artificial contemporáneos separan radicalmente el cómputo de su estado. Un modelo de lenguaje no recuerda: cada conversación se reconstruye a partir de un contexto inyectado, y la memoria se externaliza en bases vectoriales, perfiles de usuario o resúmenes. Paralelamente, los simuladores neuronales alcanzan una fidelidad notable en la dinámica de spiking, pero el estado aprendido vive en la memoria del proceso y desaparece al terminar la simulación. Por otro lado, las arquitecturas cognitivas clásicas modelan ciclos de percepción, memoria de trabajo y memoria de largo plazo, pero con un sustrato simbólico rígido y ajena a la plasticidad biológica y a las bases de datos modernas.

Ninguno de esos tres mundos, por separado, permite estudiar lo que aquí interesa: un cuerpo que **aprende, recuerda y persiste** entre sesiones, con plasticidad local y memoria consultable. La motivación central de esta tesis es que la persistencia no debe ser una aplicación que envuelve al lenguaje, sino una **propiedad semántica del propio lenguaje**. Igual que las bases de datos desplazaron a los archivos como sustrato de los sistemas de información, Soma propone que la base de datos desplace a la memoria del proceso como sustrato del estado de un cuerpo neuronal.

## 1.2 Planteamiento del problema

El problema se descompone en cuatro brechas:

- **P1 (conceptual).** No existe una noción formal, precisa y ejecutable de *cuerpo neuronal persistente*. Los términos "agente", "memoria" y "cerebro" se usan de forma vaga y no permiten comparar sistemas.
- **P2 (de lenguaje).** No existe un lenguaje de programación con memoria episódica, semántica y procedimental como primitivas de primera clase, junto con plasticidad sináptica en el mismo runtime.
- **P3 (de evaluación).** No hay una metodología estándar para medir retención, interferencia y olvido catastrófico en sistemas con memoria persistente, lo que hace incomparables las afirmaciones de los distintos proyectos.
- **P4 (de ingeniería).** No se conoce el coste real de ejecutar un cerebro sobre SQL ni qué partes deben ser kernels nativos para que la latencia sea aceptable.

## 1.3 Preguntas de investigación

- **RQ1.** ¿Es viable definir y ejecutar un cuerpo neuronal cuyo estado completo sea persistente en una base de datos relacional, sin perder la capacidad de ejecutar scripts dinámicamente?
- **RQ2.** ¿Qué semántica de memoria (episódica, semántica, procedimental, estructural) permite una recuperación útil sin depender de un contexto creciente, y cómo se consolida y se olvida?
- **RQ3.** ¿Cómo interactúan la plasticidad local (STDP, hebbiana, homeostasis) y la memoria global (consolidación, replay) sin degradar el aprendizaje previo de forma catastrófica?
- **RQ4.** ¿Qué coste de latencia y de almacenamiento tiene un intérprete de este tipo, y qué operaciones deben implementarse como kernels nativos?

## 1.4 Hipótesis

Las hipótesis se enuncian de forma falsable y provisional; los umbrales concretos se preregistran antes de la fase experimental (§6.5).

- **H1 (viabilidad).** Un subconjunto suficiente de la semántica de un cuerpo neuronal puede representarse relacionalmente y ejecutarse en sesiones independientes sin pérdida de información relevante.
- **H2 (retención).** Con un presupuesto de almacenamiento fijo, la recuperación híbrida (vector + texto + saliencia + recencia) con consolidación por replay supera en retención a una línea base de RAG plano.
- **H3 (rendimiento).** Una VM en C con kernels nativos permite ticks de $10^4$ neuronas en menos de 1 ms y recuperaciones p95 por debajo de 50 ms con $10^4$ engramas.
- **H4 (seguridad).** Un sandbox por proceso con modelo de capacidades permite ejecutar scripts recuperados de la memoria sin acceso no autorizado al sistema.

## 1.5 Objetivos

**Objetivo general.** Diseñar, especificar y evaluar Soma como lenguaje interpretado para cuerpos neuronales persistentes sobre un sustrato relacional.

**Objetivos específicos.**

- **OE1.** Formular un modelo formal de cuerpo neuronal persistente con invariantes verificables.
- **OE2.** Diseñar el lenguaje Soma: tipos, gramática, semántica operacional y modelo de seguridad.
- **OE3.** Especificar una arquitectura de referencia (VM, motor neuronal, capa de memoria SQL, planificador, sandbox).
- **OE4.** Implementar un prototipo mínimo ejecutable en C11 + SQLite.
- **OE5.** Evaluar el prototipo con los benchmarks de §6 y contrastar H1–H4.
- **OE6.** Publicar especificación, código y datos de forma reproducible.

## 1.6 Contribuciones

- **C1 (teórica).** Un modelo formal de *cuerpo neuronal persistente* y una taxonomía operativa de memoria.
- **C2 (de lenguaje).** Soma, un lenguaje con memoria y plasticidad como primitivas, con gramática y semántica completas.
- **C3 (arquitectónica).** Una arquitectura de referencia que usa SQL como sustrato de ejecución y un esquema de datos con invariantes.
- **C4 (metodológica).** Un conjunto de benchmarks y métricas para evaluar sistemas de memoria persistente en agentes.
- **C5 (práctica).** Un prototipo abierto y reproducible.
- **C6 (empírica).** Evidencia preliminar sobre retención, interferencia, latencia y seguridad.

## 1.7 Alcance y no-objetivos

Esta tesis **no** afirma que Soma produzca conciencia, experiencia ni inteligencia general. Tampoco persigue fidelidad biológica celular: usa modelos fenomenológicos (LIF y, opcionalmente, Izhikevich) y no dinámica de Hodgkin–Huxley completa. No es un framework de aprendizaje automático ni compite en fidelidad con Brian2 o NEST. No es un modelo de lenguaje: puede consumir embeddings o modelos como componentes, pero su objeto es el cuerpo persistente. El prototipo se limita a una máquina; la concurrencia multi-proceso se estudia con PostgreSQL y no con SQLite.

## 1.8 Metodología

Se adopta el paradigma de *design science* (Hevner et al., 2004): construir un artefacto, evaluarlo y iterar. El ciclo se organiza en cuatro actividades: especificación formal, implementación del prototipo, experimentación controlada y revisión del diseño. La reproducibilidad se trata como requisito: semillas fijas, hardware documentado, preregistro de métricas y liberación de código, datos y resultados. Los detalles experimentales están en el capítulo 6.

## 1.9 Estructura del documento

El capítulo 2 revisa el estado del arte y concluye con el vacío que justifica la tesis. El capítulo 3 desarrolla el marco teórico: definiciones, modelo formal, semántica, taxonomía de memoria, plasticidad y consolidación. El capítulo 4 presenta el diseño del lenguaje. El capítulo 5 la arquitectura de implementación y el esquema de datos. El capítulo 6 la metodología de evaluación. El capítulo 7 discute las contribuciones esperadas; el 8, los riesgos, las limitaciones y las cuestiones éticas; el 9, el plan de trabajo; y el 10 concluye.

---

# 2. Estado del arte

## 2.1 Simuladores neuronales

Los simuladores de redes de spiking son el pariente más cercano en el plano del cómputo neuronal. **NEST** (Gewaltig y Diesmann, 2007) es una referencia en escalabilidad y modelos biológicos. **Brian2** (Goodman y Brette, 2008) popularizó la definición de modelos en Python con ecuaciones y generación de código. **Nengo** (Bekolay et al., 2014) aporta un modelo funcional de representación distribuida. **ANNarchy** (Vitay et al., 2015) genera código para paralelizar simulaciones. En hardware, **SpiNNaker** (Furber et al., 2014) y **Loihi** (Davies et al., 2018) exploran el cómputo neuromórfico.

La fortaleza común es la fidelidad dinámica y la escalabilidad de la simulación. El déficit relevante para esta tesis es que el estado del agente (pesos, episodios, habilidades) se concibe como el estado del experimento, no como una identidad que persiste y se consulta entre sesiones. La memoria, cuando existe, es externa al simulador.

## 2.2 Arquitecturas cognitivas

**Soar** (Laird, 2012) modela ciclos de decisión con memoria de trabajo, memoria procedimental y memoria semántica sobre reglas. **ACT-R** (Anderson et al., 2004) integra módulos de memoria declarativa y activación con estimaciones de tiempos de respuesta. **LIDA** (Franklin y Madl, 2014) articula teorías de conciencia global con memoria episódica y aprendizaje. **CLARION** combina procesos implícitos y explícitos.

Estas arquitecturas sí tienen memoria de largo plazo y ciclos cognitivos, y su vocabulario inspira el de esta tesis. Sus límites son el sustrato simbólico y monolítico, la escasa plasticidad subsimbólica y la ausencia de una base de datos moderna e inspeccionable como sustrato.

## 2.3 Memoria en sistemas de IA contemporáneos

La memoria externa se ha vuelto un componente estándar de los sistemas basados en modelos de lenguaje: **redes de memoria** (Weston et al., 2015), **Neural Turing Machines** (Graves et al., 2014), **RAG** (Lewis et al., 2020), bases vectoriales con índices aproximados como **HNSW** (Malkov y Yashunin, 2018) y agentes con gestión de memoria tipo sistema operativo como **MemGPT** (Packer et al., 2023). En paralelo, el aprendizaje continuo estudia el olvido catastrófico con regularización (**EWC**, Kirkpatrick et al., 2017), *replay* (Rolnick et al., 2019) y la teoría de sistemas de aprendizaje complementarios (McClelland et al., 1995; Kumaran et al., 2016).

La fortaleza es la recuperación a gran escala. El déficit es que la memoria es un servicio externo al cómputo: no hay plasticidad en el sustrato, no hay memoria procedimental ejecutable y el contexto sigue siendo el cuello de botella que se intenta aliviar.

## 2.4 Lenguajes interpretados y DSLs científicos

**CPython** demuestra que un intérprete en C con una VM de bytecode es una base sólida y extensible. **Lua** demuestra el valor de un lenguaje pequeño y embebible. **SQLite** (Hipp et al., 2022) demuestra que una base de datos relacional completa puede convivir en el mismo proceso que un programa C. Los DSL científicos (Brian2, Nengo, Modelica) muestran que una sintaxis familiar reduce la barrera de adopción.

La lección para Soma es doble: la VM debe orquestar, no computar; y los bucles numéricos calientes deben vivir en kernels nativos, como NumPy en Python.

## 2.5 Tabla comparativa

| Criterio | NEST / Brian2 | Soar / ACT-R | RAG / MemGPT | Soma (propuesto) |
|---|---|---|---|---|
| Plasticidad de spiking | Sí | No | No | Sí (STDP, hebbiana, homeostasis) |
| Memoria persistente entre sesiones | Parcial (checkpoints) | Sí (simbólica) | Sí (externa) | Sí (relacional, nativa) |
| Memoria procedimental ejecutable | No | Reglas | Parcial (herramientas) | Sí (scripts versionados) |
| Recuperación híbrida de recuerdos | No | Activación simbólica | Sí | Sí |
| Consolidación y olvido | No | Decaimiento | Heurísticas | Sí (primitivas del lenguaje) |
| Sandbox de scripts almacenados | No aplica | No | Riesgo abierto | Sí (capacidades) |
| Inspección total del estado | Limitada | Limitada | Limitada | Sí (la BD es la verdad) |
| Lenguaje propio con estos tipos | No | Arquitectura, no lenguaje | No | Sí |

## 2.6 Vacío y posicionamiento

Ningún sistema reúne (a) plasticidad local de spiking, (b) memoria relacional persistente con tipos de memoria, (c) scripts como memoria procedimental ejecutable y (d) sesiones concurrentes sobre una misma identidad, todo dentro de un lenguaje con semántica formal. Ese es el vacío que Soma ocupa. La originalidad no está en cada pieza por separado, sino en su unificación bajo una noción precisa de cuerpo persistente y en el sustrato SQL como parte del lenguaje.

---

# 3. Marco teórico

## 3.1 Definiciones

**Definición 1 (Cuerpo neuronal).** Un cuerpo neuronal es una tupla
$$B = (L, R, M, A, \Phi, \Psi)$$
donde $L$ es un programa escrito en el lenguaje, $R$ la red neuronal estructural, $M$ el almacén de memoria, $A$ los interface con el entorno (sensores y actuadores), $\Phi$ las reglas de plasticidad y $\Psi$ las funciones de recuperación y consolidación.

**Definición 2 (Sesión).** Una sesión es una ejecución de $B$ desde $t_0$ hasta $t_1$ por un proceso, identificada por `session_id`, que al abrirse carga un estado persistente y al cerrarse deja un estado consistente. Varias sesiones pueden adherirse al mismo cuerpo en distintos intervalos; la concurrencia se regula en §5.6.

**Definición 3 (Engrama).** Un engrama es la unidad mínima de memoria almacenada: una tupla $e = (id, tipo, contenido, E, s, t_c, t_a, n_a)$ con embedding $E$, saliencia $s \in [0,1]$, fecha de creación $t_c$, último acceso $t_a$ y número de accesos $n_a$.

**Definición 4 (Cerebro estructural).** El cerebro estructural es el conjunto de neuronas, sinapsis, pesos y parámetros de plasticidad que definen la dinámica de $R$ en un instante dado.

**Definición 5 (Memoria de trabajo).** La memoria de trabajo es una caché acotada $C_t$ con $|C_t| \le K$, no persistente por contrato, que contiene los engramas activos durante un pensamiento.

**Definición 6 (Consolidación).** La consolidación es la transformación de memoria episódica en memoria semántica o procedimental mediante replay, resumen, fusión y promoción, preservando la trazabilidad.

**Definición 7 (Olvido).** El olvido es la reducción de la probabilidad de recuperación de un engrama por decaimiento o interferencia, o su eliminación explícita por decisión del usuario o del programa. El olvido no es un fallo: es una operación de primera clase.

**Definición 8 (Identidad persistente).** Un cuerpo conserva identidad a través de sesiones si mantiene el mismo `brain_id` y satisface los invariantes INV1–INV6 de §3.2, independientemente de que cambien sus pesos o su memoria.

## 3.2 Modelo formal

El estado del cuerpo en el instante $t$ se define como
$$S_t = (W_t, M_t, C_t, \theta_t),$$
donde $W_t$ son los pesos sinápticos, $M_t$ el almacén persistente, $C_t$ la memoria de trabajo y $\theta_t$ los parámetros homeostáticos y de plasticidad.

La dinámica es una función de transición
$$S_{t+1} = f_\Phi(S_t, x_t),$$
donde $x_t$ es el estímulo externo. La observación (respuesta del cuerpo a una consulta $q$) es
$$y_t = \Psi(S_t, q).$$

La plasticidad modifica pesos por la regla
$$w_{ij,t+1} = \mathrm{clip}\big(w_{ij,t} + \Delta_{STDP} + \Delta_{homeo},\; w_{min}, w_{max}\big).$$

La recuperación ordena los engramas por una función de puntuación
$$s(e,q) = \alpha\,\cos(E_e, E_q) + \beta\,\mathrm{BM25}(e,q) + \gamma\,s_e + \delta\,\mathrm{rec}(e) - \epsilon\,\mathrm{int}(e),$$
con pesos calibrables y cada término normalizado a $[0,1]$. La consolidación aplica un operador $\kappa$ sobre subconjuntos de $M_t$ seleccionados por replay.

**Invariantes del modelo.**

- **INV1 (Persistencia).** Al cerrar una sesión de forma ordenada o tras recuperación de un fallo, existe un estado $S_t$ recuperable que satisface el esquema de §5.3.
- **INV2 (Acotamiento).** $|C_t| \le K$ en todo momento; la memoria de trabajo nunca crece con el historial.
- **INV3 (Auditoría).** Toda operación de recuperación queda registrada de forma append-only con consulta, candidatos, puntuaciones y uso posterior.
- **INV4 (Atomicidad).** Cada unidad de efecto se ejecuta en una transacción: o se aplica completa, o no se aplica.
- **INV5 (Determinismo).** Con la misma semilla, el mismo estado inicial y la misma secuencia de estímulos, el resultado es idéntico salvo concurrencia explícita documentada.
- **INV6 (Evolución).** Todo cambio de esquema tiene migración explícita, reversible o con respaldo previo.

## 3.3 Semántica operacional

Se define un pequeño paso de evaluación con reglas de la forma $\langle P, S \rangle \to \langle P', S' \rangle$. Ejemplos representativos:

**Recordar.** Si $e$ se evalúa a un engrama válido y quedan cuota de memoria:
$$\frac{\langle e, S \rangle \to \langle e, S \rangle \quad |M_e| + 1 \le Q_{max}}{\langle \texttt{recordar } e,\; S \rangle \to \langle \texttt{unit},\; S[e \mapsto \mathrm{insert}(M, e)] \rangle}$$

**Recuperar.** La consulta $q$ produce el ranking $R_k(q)$ de hasta $k$ engramas sobre $M$; el resultado es una lista inmutable y se registra en el log:
$$\frac{\langle q, S \rangle \to \langle q, S \rangle \quad R_k(q) = \mathrm{top}_k\{e \in M : s(e,q)\}}{\langle \texttt{recuperar}(q, k),\; S \rangle \to \langle R_k(q),\; S[\mathrm{log} \mapsto \mathrm{log} \cup \{(q, R_k(q), t)\}] \rangle}$$

**Pensar.** Ejecuta $n$ ticks del motor neuronal actualizando $W$ según $\Phi$ y $C$ según la activación:
$$\frac{W' = \Phi^n(W, C) \quad C' = \mathrm{activar}(C, R)}{ \langle \texttt{pensar } n,\; (W,M,C,\theta) \rangle \to \langle \texttt{unit},\; (W',M,C',\theta) \rangle}$$

**Consolidar.** Selecciona un conjunto $E' \subseteq M$ por replay y aplica $\kappa$ de forma transaccional:
$$\frac{E' = \mathrm{replay}(M, k) \quad M' = \kappa(M, E')}{\langle \texttt{consolidar}(k),\; S \rangle \to \langle \texttt{unit},\; S[M \mapsto M'] \rangle}$$

La semántica completa de las primitivas se especifica en el capítulo 4 y en el Apéndice A.

## 3.4 Taxonomía de memoria

| Tipo | Contenido | Persistencia | Mutabilidad | Consulta típica | Decaimiento |
|---|---|---|---|---|---|
| De trabajo | Engramas activos | No (RAM) | Alta | Acceso directo | Por tick |
| Episódica | Eventos con tiempo y contexto | Sí | Append + saliencia | Similitud + recencia | Sí |
| Semántica | Hechos consolidados | Sí | Fusión y corrección | Similitud + texto | Lento |
| Procedimental | Scripts y habilidades | Sí | Versionado inmutable | Nombre + versión | No (explícito) |
| Estructural | Pesos y conexiones | Sí | Plasticidad | Acceso por neurona | Homeostasis |
| Asociativa | Enlaces entre engramas | Sí | Refuerzo | Grafo | Sí |
| De identidad | Metadatos del cuerpo | Sí | Auditoría | `brain_id` | No |

La distinción entre memoria episódica y semántica sigue a Tulving (1972) y a los sistemas de memoria de Squire (2004); la separación entre adquisición rápida y consolidación lenta sigue la teoría de sistemas de aprendizaje complementarios (McClelland et al., 1995; Kumaran et al., 2016).

## 3.5 Plasticidad y homeostasis

**Neurona LIF.** Para la neurona $i$:
$$\tau_m \frac{dv_i}{dt} = -(v_i - v_{rest}) + R\, I_i(t),$$
con disparo cuando $v_i \ge \theta$, reinicio $v_i \leftarrow v_{reset}$ y periodo refractario $t_{ref}$.

**STDP.** Con $\Delta t = t_{post} - t_{pre}$:
$$\Delta w = \begin{cases} A_+ \exp(-\Delta t / \tau_+) & \Delta t > 0 \\[2pt] -A_- \exp(\Delta t / \tau_-) & \Delta t \le 0 \end{cases}$$
Esta regla se basa en los resultados experimentales de Markram et al. (1997) y Bi y Poo (1998), y en su análisis computacional de Song et al. (2000).

**Modulación por recompensa (R-STDP).** $\Delta w \leftarrow M(t)\,\Delta w$, con $M(t)$ una señal de recompensa o neuromodulador.

**Homeostasis.** Se aplica un ajuste multiplicativo para mantener la tasa de disparo $\bar r_i$ cerca del objetivo $r^*$:
$$w_{ij} \leftarrow w_{ij}\,\big(1 - \eta(\bar r_i - r^*)\big),$$
seguido de normalización si excede $w_{max}$.

## 3.6 Recuperación, consolidación y olvido

La recuperación combina similitud vectorial, coincidencia textual, saliencia, recencia e interferencia (§3.2). La calibración de $\alpha,\beta,\gamma,\delta,\epsilon$ se realiza con un conjunto de validación y se preregistra.

La consolidación opera como un "sueño" del cuerpo: selecciona episodios por replay ponderado por saliencia, los resume, fusiona duplicados, los promueve a semánticos y actualiza el grafo asociativo. Es transaccional y auditable.

El olvido tiene dos formas: pasivo (decaimiento de saliencia $s(t) = s_0 e^{-\lambda \Delta t}$ y penalización por interferencia) y activo (`olvidar(id)`, con borrado o anonimización según política). Un engrama se archiva si $s < \tau_f$ y su edad supera $T_f$, pero el log de auditoría no se borra salvo petición expresa, conforme a la política de retención.

## 3.7 Límites teóricos reconocidos

La capacidad de almacenamiento sináptico es finita y está sujeta a interferencia (Fusi et al., 2005; Benna y Fusi, 2016), y la capacidad de memorias asociativas tipo Hopfield (1982) escala aproximadamente con $0.14N$. La búsqueda aproximada de vecinos no es exacta por definición (Malkov y Yashunin, 2018). Soma no evade estos límites: la tesis es que una arquitectura con consolidación explícita, olvido y tipos de memoria los gestiona mejor que un contexto monolítico creciente. Los límites se discuten de nuevo en §8.2.

---

# 4. Diseño del lenguaje Soma

## 4.1 Principios de diseño

- **P1. Familiaridad.** Sintaxis tipo Python (indentación significativa, expresiones usuales) para reducir la barrera de adopción.
- **P2. Memoria como primitiva.** `recordar`, `recuperar`, `olvidar` y `consolidar` son palabras clave, no funciones de una biblioteca.
- **P3. Efectos explícitos.** Las operaciones que modifican estado persistente o ejecutan ticks se distinguen visualmente y son auditables.
- **P4. Determinismo por defecto.** Semilla obligatoria en operaciones aleatorias; el orden de iteración de la red es determinista.
- **P5. Seguro por defecto.** Los scripts almacenados se ejecutan en un sandbox con capacidades limitadas.
- **P6. Inspeccionable.** La base de datos es la fuente de verdad; cualquier estado puede consultarse con SQL.
- **P7. VM que orquesta, kernel que computa.** El bytecode expresa intención; los bucles numéricos son operaciones nativas.
- **P8. Composición en lugar de herencia.** No hay clases ni herencia; hay tipos nativos, structs y funciones.
- **P9. Versionado inmutable.** Un script guardado es un artefacto con hash y versión; nunca se muta, se reemplaza.

## 4.2 Unidades del programa

Un programa Soma se compone de: `cerebro` (estructura de red), `cuerpo` (identidad, memoria y ciclo), `neurona` y `sinapsis` (declaraciones estructurales), `fn` (funciones), `script` (unidad versionada) e `import` (módulos). Todo programa termina en un `cuerpo` ejecutable o en una sesión que lo carga.

## 4.3 Sistema de tipos

Tipado dinámico con anotaciones opcionales y verificación estática opcional (`soma check`). Los tipos nativos son: `entero` (i64), `decimal` (f64), `booleano`, `texto`, `vector` (f32/f64), `matriz`, `neurona`, `sinapsis`, `red`, `cerebro`, `engrama`, `script`, `sesion`, `cuerpo`, `cursor` (resultado SQL opaco), `nulo` y `unidad` (retorno vacío). Los errores de tipo son en tiempo de ejecución, salvo los detectables estáticamente.

## 4.4 Gramática

La gramática completa en notación EBNF está en el Apéndice A. El resumen es:

```ebnf
programa     = { declaracion } ;
declaracion  = cerebro | cuerpo | neurona | sinapsis | funcion | script | import | sentencia ;
cerebro      = "cerebro" IDENT "{" { seccion_cerebro } "}" ;
seccion_cerebro = capas | conexiones | parametros ;
capas        = "capas" ":" { IDENT ":" ENTERO "x" IDENT [ "(" args ")" ] } ;
conexiones   = "sinapsis" ":" { IDENT "->" IDENT ":" IDENT "(" args ")" } ;
cuerpo       = "cuerpo" IDENT "{" [ "red" ":" IDENT ] [ "memoria" ":" tipos ]
               [ "ciclo" ":" bloque ] "}" ;
tipos        = IDENT { "+" IDENT } ;
sentencia    = asignacion | si | mientras | para | retorna | recordar
             | recuperar | olvidar | consolidar | excitar | pensar
             | llamada | bloque_transaccion | imprimir ;
recordar     = "recordar" expresion [ "como" IDENT ] [ "saliencia" "=" NUM ] ;
recuperar    = "recuperar" "(" expresion [ "," "limite" "=" ENTERO ] ")" ;
consolidar   = "consolidar" [ "(" expresion ")" ] ;
excitar      = "excitar" expresion "con" expresion ;
pensar       = "pensar" ENTERO ;
bloque_transaccion = "en_transaccion" "{" { sentencia } "}" ;
```

## 4.5 Primitivas semánticas

**Red y plasticidad.**

- `excitar capa con vector`: inyecta corriente o tasa en una capa.
- `pensar n`: ejecuta $n$ ticks; devuelve el número de spikes por capa.
- `leer capa`: devuelve el vector de actividad actual.
- `conectar pre -> post con regla`: crea sinapsis.
- `ajustar sinapsis`: modifica parámetros de plasticidad.
- `estado red`: snapshot consultable.

**Memoria.**

- `recordar valor como tipo saliencia = s`: inserta un engrama.
- `recuperar(consulta, limite = k)`: devuelve una lista inmutable ordenada.
- `olvidar id`: archiva o elimina según política.
- `consolidar(k)`: ejecuta replay y consolidación sobre hasta $k$ episodios.
- `conectar e1 e2 peso`: añade un enlace asociativo.
- `explicar id`: devuelve procedencia y log de recuperaciones.

**Scripts.**

- `guardar_script nombre, fuente`: crea una versión inmutable y devuelve su hash.
- `recuperar_script(nombre, version = "ultima")`: devuelve un script.
- `ejecutar script, args...`: lo ejecuta en el sandbox de la sesión.

**Sesión y cuerpo.**

- `abrir_sesion(brain_id)`: adhiere el proceso a un cuerpo.
- `cargar_cuerpo(nombre)`: carga el programa persistente.
- `guardar()`: checkpoint explícito.
- `cerrar_sesion()`: cierre ordenado.

**SQL.**

- `db.consulta(sql, parametros)`: acceso parametrizado de solo lectura por defecto.
- `db.ejecuta(sql, parametros)`: escritura solo si la capacidad `db:write` está concedida.

## 4.6 Programa de ejemplo

```soma
cerebro Mio {
  capas {
    sensorial:   128 x Sensorial(linear)
    asociativa:  512 x LIF(tau = 20ms, theta = 1.0)
    motora:       64 x LIF(tau = 20ms, theta = 1.0)
  }
  sinapsis {
    sensorial  -> asociativa: Hebbiana(lr = 0.01, max = 1.0)
    asociativa -> motora:     STDP(ventana = 20ms, A_mas = 0.01, A_menos = 0.012)
  }
}

cuerpo Aprendiz {
  red: Mio
  memoria: episodica + semantica + procedimental
  ciclo: {
    estimulo = percibir()
    excitar Mio.sensorial con codificar(estimulo)
    pensar 50
    respuesta = decodificar(Mio.motora)
    actuar(respuesta)
    recordar estimulo como episodica saliencia = 0.6
    si confianza(respuesta) > 0.8 {
      consolidar(10)
    }
  }
}
```

El ejemplo es intencionalmente mínimo; el Apéndice C desarrolla un cuerpo que aprende una asociación, guarda la habilidad como script y la recupera en una sesión posterior.

## 4.7 Modelo de ejecución

El pipeline es análogo al de CPython:

```
fuente → lexer → parser → AST → compilador → bytecode → VM de pila
                                     ↓
                              pool de constantes
                                     ↓
                           kernels nativos (C)
                                     ↓
                        capa de memoria (SQLite / PostgreSQL)
```

**Conjunto mínimo de instrucciones** (≈50 opcodes, agrupados):

| Grupo | Opcodes |
|---|---|
| Pila y constantes | `PUSH_CONST`, `POP`, `DUP`, `SWAP` |
| Aritmética | `ADD`, `SUB`, `MUL`, `DIV`, `MOD`, `NEG`, `POW` |
| Comparación y lógica | `EQ`, `NE`, `LT`, `LE`, `GT`, `GE`, `AND`, `OR`, `NOT` |
| Control | `JUMP`, `JUMP_IF_FALSE`, `CALL`, `RETURN`, `LOOP` |
| Variables | `LOAD`, `STORE`, `LOAD_GLOBAL`, `STORE_GLOBAL` |
| Colecciones | `BUILD_VECTOR`, `BUILD_DICT`, `INDEX`, `SET_INDEX` |
| Red | `NEW_NEURON`, `NEW_SYNAPSE`, `EXCITE`, `TICK`, `READ_LAYER`, `SET_PARAM` |
| Memoria | `MEM_STORE`, `MEM_RECALL`, `MEM_FORGET`, `MEM_CONSOLIDATE`, `MEM_LINK` |
| Scripts | `SCRIPT_SAVE`, `SCRIPT_LOAD`, `SCRIPT_RUN` |
| Sesión | `SESSION_OPEN`, `SESSION_CLOSE`, `TX_BEGIN`, `TX_COMMIT`, `TX_ROLLBACK` |
| E/S | `PRINT`, `INPUT`, `ACT` |
| Nativos | `NATIVE_CALL idx, argc` |
| Depuración | `TRACE`, `BREAK` |

**Unidades de efecto y transacciones.** Por defecto, cada sentencia de efecto (`recordar`, `pensar`, `consolidar`, llamada a script) es una unidad transaccional. `en_transaccion { ... }` agrupa varias sentencias en una sola transacción con rollback ante error.

**Planificador.** Un ciclo cooperativo: eventos de entrada → bytecode → efectos → tick(s) → persistencia. Las sesiones concurrentes se coordinan con bloqueo optimista por versión de cerebro (§5.6).

## 4.8 Errores y diagnóstico

Cada error incluye código, mensaje, archivo, línea y columna, y un identificador de traza. Familias: `E_SINTAXIS`, `E_TIPO`, `E_MEMORIA`, `E_RED`, `E_SESION`, `E_SANDBOX`, `E_SQL`, `E_LIMITE`. Los errores de script guardado incluyen la versión y el hash del script que falló.

## 4.9 Seguridad

El modelo es de **capacidades explícitas**: `fs:read`, `fs:write`, `net`, `db:read`, `db:write`, `red:run`. Por defecto, un script recuperado de la memoria solo recibe `db:read` del cuerpo y ninguna capacidad de red ni de sistema de archivos. El sandbox es un proceso hijo con límites de CPU, memoria y tiempo, aislamiento de espacios de nombres (o `seccomp` en Linux), y comunicación por un canal restringido. Los scripts guardados llevan procedencia (quién, cuándo, sesión, hash del padre) y se versionan; la autogeneración de scripts requiere una revisión explícita antes de recibir capacidades. La seguridad se evalúa con fuzzing del parser y pruebas negativas de escape (Apéndice F).

## 4.10 Versionado y compatibilidad

El lenguaje y la base de datos siguen versionado semántico. La especificación declara compatibilidad hacia atrás por versión mayor; las migraciones de esquema se versionan y se prueban con bases de datos sintéticas de varias generaciones. Un script guardado declara la versión del lenguaje con la que se compiló y la VM conserva un modo de compatibilidad para las dos versiones anteriores.

---

# 5. Arquitectura de implementación

## 5.1 Vista general

```mermaid
flowchart TB
    subgraph Proceso principal
        CLI[CLI / REPL] --> LEX[Lexer]
        LEX --> PAR[Parser]
        PAR --> AST[AST]
        AST --> COMP[Compilador]
        COMP --> BC[Bytecode]
        BC --> VM[VM de pila]
        VM --> K1[Motor neuronal nativo]
        VM --> K2[Kernels numéricos]
        VM --> MEM[Capa de memoria]
        VM --> SB[Gestor de sandbox]
    end
    MEM --> DB[(SQLite / PostgreSQL)]
    SB --> PROC[Proceso sandbox]
    PROC -. canal restringido .-> MEM
    DB --> IDX[FTS5 + vectores]
    VM --> OBS[Observabilidad / métricas]
```

## 5.2 Componentes

- **Frontend.** Lexer, parser de descenso recursivo y AST con posiciones de origen.
- **Compilador.** Verificación estática opcional, resolución de nombres y generación de bytecode con pool de constantes.
- **VM.** Máquina de pila con registro de marco y manejo de excepciones; las operaciones pesadas delegan en kernels.
- **Motor neuronal.** LIF, STDP, homeostasis, propagación dispersa.
- **Capa de memoria.** Repositorio sobre SQL con consultas preparadas, recuperación híbrida y consolidación.
- **Planificador.** Ciclo cooperativo y unidades transaccionales.
- **Sandbox.** Procesos aislados para scripts almacenados.
- **Observabilidad.** Métricas, trazas y log de recuperaciones.

## 5.3 Almacenamiento

El esquema completo está en el Apéndice B. Las entidades principales son: `brains`, `bodies`, `layers`, `neurons`, `synapses`, `plasticity_rules`, `engrams`, `engram_links`, `engram_vectors`, `scripts`, `script_versions`, `sessions`, `recalls`, `consolidations`, `metrics` y `audit_log`.

Decisiones de almacenamiento:

- **SQLite en WAL** para el prototipo: un archivo, transacciones ACID, un solo escritor. Adecuado para una sesión activa o pocas.
- **PostgreSQL + pgvector** para concurrencia real: MVCC, réplicas de lectura y vectores indexados.
- **Búsqueda híbrida**: FTS5 (SQLite) o `tsvector` (PostgreSQL) para el término textual; `sqlite-vec` o pgvector con HNSW para el término semántico.
- **Embeddings**: interfaz `Embedder` con dos implementaciones, `Externo` (proceso auxiliar, MVP) y `Local` (modelo pequeño embebido, trabajo futuro). La dimensión se fija por cuerpo y se valida con un CHECK.
- **Backups**: copia en caliente del archivo (SQLite) o `pg_dump`/PITR (PostgreSQL), con verificación de integridad.

## 5.4 Motor neuronal

- **Representación**: estructura de arrays (SoA) para los estados de neurona y matriz dispersa CSR para sinapsis.
- **Simulación dirigida por eventos**: cola de spikes; solo se procesan neuronas activas.
- **Precisión**: float32 por defecto, float64 configurable para validación.
- **Paralelismo**: OpenMP opcional por capas; GPU (CUDA/Vulkan) como trabajo futuro.
- **Plasticidad por lotes**: las actualizaciones STDP se agregan por ventana temporal para evitar escrituras por spike.
- **Determinismo**: orden de iteración fijo, reducciones deterministas y semilla explícita.
- **Validación**: comparación numérica contra Brian2 con tolerancias documentadas (§6.3, B6).

## 5.5 Memoria y consolidación

La recuperación se implementa en dos etapas: candidatos por índice (vectorial y textual) y reordenamiento con la función de score completa. La consolidación corre como un trabajo del planificador (o un proceso separado) con una política de replay: muestreo proporcional a saliencia, diversidad por embedding y antigüedad máxima. Cada consolidación registra entradas procesadas, fusiones y promociones en `consolidations`.

## 5.6 Sesiones y concurrencia

Cada cuerpo tiene una versión monotónica. Al abrir una sesión se lee la versión; al escribir se compara y se incrementa (bloqueo optimista). Si la versión cambió, la transacción se reintenta o se aborta con `E_SESION`. En SQLite, el escritor único serializa; en PostgreSQL, `SELECT ... FOR UPDATE` o aislamiento serializable según operación. Un fallo del proceso se recupera desde WAL (SQLite) o desde el log transaccional (PostgreSQL), garantizando INV1 e INV4.

## 5.7 Presupuestos de rendimiento

Los objetivos preliminares se tratan como hipótesis a validar, no como promesas:

| Operación | Objetivo preliminar |
|---|---|
| Tick de $10^4$ neuronas / $10^5$ sinapsis | < 1 ms (event-driven, C) |
| Recuperación p95 con $10^4$ engramas | < 50 ms |
| `recordar` (una fila + embedding) | < 5 ms |
| Consolidación de 100 episodios | < 1 s |
| Carga de sesión | < 200 ms |

## 5.8 Despliegue

Dos modos: **embebido** (un ejecutable `soma` + un archivo `.db`, ideal para desarrollo y para un solo cuerpo) y **servidor** (proceso con PostgreSQL, múltiples sesiones y sandbox de scripts). El mismo bytecode es portable entre ambos; lo único que cambia es el adaptador de almacenamiento.

## 5.9 Estado de implementación (actualización, diciembre 2026)

Esta sección distingue el diseño objetivo (§4.7, §5.1–§5.8) del estado real del prototipo a la fecha, para que ningún lector confunda la arquitectura propuesta con lo ya construido.

**Implementado y verificado** (repositorio `Soma`; `make test` verde: tests C, CLI y 154 tests del frontend):

- **Frontend** Python: lexer, parser recursivo descendente y codegen a C; `soma run <archivo.soma>` ejecuta programas de una neurona (LIF/Izhikevich/AdEx/Hodgkin-Huxley/bicompartimental), pares pre→post y redes, escribiendo CSV completo o por eventos (`--spikes`), con `launch.solver` euler/midpoint/rk4 verdadero en neurona única LIF y en par/red con la corriente sináptica congelada por paso (la VM exige euler); análisis dimensional de unidades en compilación.
- **Runtime C11** (`soma_sim`): neuronas LIF, Izhikevich, AdEx, Hodgkin-Huxley y bicompartimental; sinapsis basic y chemical AMPA (doble exponencial con retardo), NMDA con bloqueo Mg²⁺, presets GABA-A/B y eléctricas (gap junctions), dopamina como factor del STDP; plasticidad pairwise/triplet/BCM, homeostasis intrínseca de umbral y poda estructural; red recurrente reproducible por semilla con balance excitación/inhibición (fracción inhibidora con reversal y conductancia propias, heterogeneidad por neurona/sinapsis e inhibición rápida, ruido gaussiano independiente o correlado entre neuronas por paso —`corr_noise_frac`, varianza total constante— y adaptación por spike) y cinco topologías (`random/spatial/smallworld/scalefree/layered`); VM de pila en C (subconjunto de opcodes de §4.7, ensamblador de texto como formato fuente) con persistencia de engramas en SQLite (`MEM_STORE`/`MEM_RECALL`, verificada entre sesiones).
- **Rendimiento medido** (Intel i5-2430M, tiempos de CPU): kernel neuronal de 8–12 ns por neurona-paso (LIF ≈ 120 M neuron-pasos/s); red de 1000 neuronas × 1 s biológico en 0.65 s de CPU (régimen esparso) y escenario balanceado heterogéneo en 0.80 s de CPU por 0.5 s biológicos. Comparativa contra NumPy en igualdad de trabajo (sin sinapsis): Soma rinde más a N=1000 y NumPy a N≥5000, incluyendo en el tiempo de Soma la generación de conectividad O(N²) y la salida a fichero (`benchmarks/bench_compare.py`). Validación cruzada adicional contra NEURON 9.0.2 (`benchmarks/bench_neuron.py`, instalado en un venv aislado con uv) y Brian2: mismo pasivo τ=20 ms, R=100 MΩ y 250 pA, con Δv(10 ms) de 0.023 mV (NEURON) / cruce de −55 mV a 18.35 ms frente a 18.3 ms de la vía C.

**Todavía diseño, no implementado:**

- **VM de bytecode/pila y memoria (§4.7, §5.2–§5.3):** existe un corte funcional en C —VM de pila con un subconjunto amplio de opcodes (aritmética y pila; control de flujo `DUP`/`SWAP`/`JUMP`/`JUMP_IF_FALSE`; neuronas LIF/Izhikevich/AdEx/Hodgkin-Huxley/bicompartimental con parámetros completos y `dt` variable (`SET_DT`); sinapsis basic/chemical/NMDA/GABA/eléctricas con retardo, taus y reversal por sinapsis, dopamina y plasticidad pairwise/triplet/BCM (más homeostasis de umbral y poda configurables); `TICK`; colecciones de §4.7 (`BUILD_VECTOR`/`BUILD_DICT`/`INDEX`/`SET_INDEX`/`COLLECTION_LEN`, globales `LOAD_GLOBAL`/`STORE_GLOBAL`), aritmética ampliada (`MOD`/`NEG`/`POW`), comparación y lógica (`EQ`–`GE`, `AND`/`OR`/`NOT`), `VOLTAGE` y monitor `RECORD_TICK`, control de flujo con llamadas (`CALL`/`RETURN`, `LOOP` con contador en pila), variables locales por frame (`LOAD`/`STORE`, 32 slots), red ampliada (`READ_LAYER`, `SET_PARAM`), E/S (`INPUT`, `INPUT_TEXT` e `INPUT_READY` por stdin, `ACT`), textos en la pila (`PUSH_TEXT`), `NATIVE_CALL` (sin/cos/sqrt/exp/log/abs/min/max y seis funciones de texto) y depuración básica (`TRACE` a stderr, `BREAK`); memoria `MEM_STORE`/`MEM_RECALL`/`MEM_RECALL_TEXT`/`MEM_RECALL_SIMILAR`/`MEM_LIST`/`MEM_RECALL_HYBRID`/`MEM_FORGET`/`MEM_FORGET_ID`/`MEM_CONSOLIDATE`/`MEM_REPLAY`/`MEM_LINK`; snapshot de la red en SQL con su registro declarativo del Apéndice B poblado en la misma transacción (`bodies`/`layers`/`neurons`/`synapses` con claves foráneas, `plasticity_rules`, `metrics` y `audit_log` append-only, `schema_migrations`); sesiones y transacciones SQLite con conflicto al abrir si otro proceso vivo tiene abierta una sesión del cuerpo (las de procesos terminados se abortan solas) y bloqueo optimista al commitear entre procesos; cada cuerpo solo ve sus propios recuerdos y las fechas guardadas son reales (UTC, ISO 8601), scripts versionados con procedencia (`parent_hash`/`author`, consultable con `script-info`); `RUN_SCRIPT` sandboxeado por proceso con BD en solo lectura), ensamblador de texto como formato fuente del prototipo y tests (`tests/test_vm.c`, `soma_sim vm`, `soma vmrun`). El compilador `.soma`→VM acepta los cinco tipos de neurona con parámetros, sinapsis de todos los tipos y networks pequeñas replicando la generación de conectividad de la vía C en las cinco topologías y con sus dinámicas (verificado por test: mismos conteos de spikes por neurona que `soma run` en los ejemplos 1–5, en una red por topología y en triplet/BCM/homeostasis/poda), además de las primitivas de cuerpo de §4.5 en su subconjunto ejecutable vía VM (`pensar`, `excitar`, `spikes`, `recordar`, `recuperar`, `recuperar_hibrido`, `olvidar`, `consolidar`, `replay`, `guardar`, `cargar`, `abrir_sesion`, `cerrar_sesion`, `en_transaccion`, `ejecutar`) y de un subconjunto de la gramática del Apéndice A: variables numéricas, expresiones, `si`/`sino`, `mientras`, `para … en rango(…)`, `imprimir` y funciones `fn`/`retorna` con parámetros por defecto, variables locales por llamada y recursión (hasta 64 niveles); dentro de una función las asignaciones son locales y las globales, de solo lectura. Los textos son valores de pleno derecho: literales con los escapes del Apéndice A, unión con `+`, comparación, conversión a y desde número, lectura por líneas (`leer_texto`, `hay_entrada`) y recuerdo del contenido de un engrama (`recuperar_texto`, `recuperar_similar`; este último no devuelve nada si ningún recuerdo comparte palabras con contenido —en cualquiera de sus formas o por sinónimo, con un léxico español local— o supera un coseno mínimo con embedder externo), con recolección automática de los que dejan de usarse. Las listas y los diccionarios también: literales, indexación y asignación de elementos, anidamiento, igualdad por contenido, recorrido con `para … en` y funciones para ordenar, trocear, dividir y unir; se comparten por referencia y el recolector admite ciclos. El aprendizaje por recompensa de §3 (R-STDP, $\Delta w = r \cdot e$ con traza de elegibilidad $e$ de constante configurable) se usa desde el programa con `aprender_con_recompensa` y `recompensar`, y las conexiones se crean con `conectar`. La red puede crecer en ejecución: altas de neuronas (`crear_neurona`), sinaptogénesis hebbiana (`brotar`), poda y baja de conexiones, con arrays dinámicos en la VM y persistencia de la red crecida en el snapshot. `aprender_caso` decide cuándo crecer (el conjunto rinde peor de lo que prometen sus partes), calibra la neurona nueva y protege lo ya aprendido. Sobre todo ello, un diálogo escrito en el propio lenguaje aprende de las correcciones del usuario y deduce respuestas a combinaciones de palabras que nunca vio (respuesta repartida en neuronas por palabra y posición, y regla contrastiva de recompensa); entiende sinónimos mediante `parecido`, que expone la relación del léxico, y distingue el orden de las palabras solo cuando el orden cambia la respuesta. Del Apéndice A ya están también el acceso con punto, `nulo`, los argumentos por nombre e `import` (con `como alias` y espacio de nombres propio), y las listas y diccionarios se guardan en la memoria como JSON (`a_json`/`de_json`). No implementado aún: las declaraciones `cerebro`, `cuerpo` y `script`; el esquema completo del Apéndice B en su forma literal en el resto de tablas (ya existen pobladas `bodies`/`layers`/`neurons`/`synapses`/`plasticity_rules`/`metrics`/`audit_log`/`schema_migrations` con FK a `brains(id)`; `brains`, `sessions` y `engrams` ya son físicamente literales —`brains(id TEXT, nombre, version, dim_embedding con CHECK, creado_en/actualizado_en TEXT)`, `sessions(id TEXT, brain_id, inicio, fin, estado con CHECK, version_inicio, pid, host)`, `engrams(contenido, saliencia, brain_id, tipo con CHECK, procedencia, accesos)`— con migración transaccional de rebuild para BDs de cortes anteriores, verificada con una BD construida en el esquema viejo; quedan como desviaciones: `scripts`/`script_versions`/`recalls`/`consolidations` ya son literales (con `hash` sin UNIQUE —re-guardar el mismo cuerpo crea versión nueva con el mismo hash—, `bytecode` siempre NULL y `aprobado` siempre 0, y `recalls.session_id` NULL cuando no hay sesión), los timestamps son TEXT en todas las tablas del diseño (incluida `schema_migrations.aplicada_en`; las `snapshot_*` no llevan ts), y `engram_vectors` se mantiene como BLOB en paralelo a la tabla virtual `engram_vec` de sqlite-vec (`vec0`, cargada desde `extensions/vec0.so` si está disponible y usada como etapa KNN de la recuperación); la consulta operativa sigue en las tablas `snapshot_*`), un modelo semántico propio empaquetado (el embedder externo del operador vía `SOMA_EMBED_CMD` ya está soportado —texto por stdin, 64 floats por stdout, con fallback al hashing interno ante cualquier fallo— y la búsqueda es indexada en dos etapas: FTS5 con prefijos primero, tabla vec0 (KNN) si la extensión cargó e índice invertido de dimensiones del embedding como último respaldo, con reordenamiento 0.7·((cos+1)/2) + 0.3·hit textual sobre embeddings deterministas por hashing de token+trigramas; benchmarks `benchmarks/bench_recovery.py` (proceso completo) y `benchmarks/bench_recovery_inprocess.py` —p95 in-process de 7.0 ms a $10^4$ engramas, dentro del objetivo de 50 ms—), la consolidación completa de §5.5 (el replay actual muestrea sin reemplazo engramas del log de recuperaciones ponderando por su nº de recuperaciones —10% por defecto, o el límite dado— y los refuerza; consolidar fusiona duplicados exactos), y el sandbox por capacidades más allá de `db:read`. El monitor `record` de `launch` ya está implementado en ambas vías (traza `time_ms,v_mv` de la neurona indicada; en red sustituye a los eventos y en VM se emite con `RECORD_TICK`, rechazado con cuerpo).
- **Sandbox por proceso con capacidades** (§4.9) y REPL interactivo.
- **Simulación dirigida por eventos y paralelismo** (§5.4): la red actual avanza por ticks de `dt` (con adyacencia CSR y salida por eventos, pero tick-driven). El presupuesto «tick de $10^4$ neuronas < 1 ms» de H3 sí se midió en el kernel actual (`benchmarks/bench_tick.py`, CPU por tick, $10^4$ neuronas): **0.16 ms/tick sin sinapsis (cumple)**, **1.5 ms/tick con $\sim$$10^5$ sinapsis en régimen esparso (no cumple)** y muy por encima en régimen de tormenta síncrona — el coste está en procesar sinapsis por tick y en la salida de spikes, justo lo que el diseño event-driven de §5.4 pretendía evitar. A $10^5$ neuronas y $\sim$$10^6$ sinapsis en régimen esparso, el coste marginal por paso medido por diferencia entre duraciones es 17.5 ms/paso (5.7M neuronas-paso/s, 57M sinapsis-paso/s; `benchmarks/bench_100k.py`), dominado por el barrido de sinapsis por tick, al que se suma una generación de conectividad $O(N^2)$ de $\sim$49 s de CPU por corrida. La mitad de H3 sobre recuperaciones SQL p95 se midió a $10^4$ engramas de dos maneras: con `benchmarks/bench_recovery.py` como proceso completo —arranque, apertura con chequeos de backfill y consulta selectiva—: p50 44–70 ms y p95 59–122 ms según la carga de la máquina entre corridas; y con `benchmarks/bench_recovery_inprocess.py` **in-process** (misma VM abierta, calentamiento fuera de la medición, 31 corridas): **p95 = 7.0 ms**, dentro del objetivo < 50 ms. El grueso del proceso completo es arranque/apertura, no la consulta.

**Correspondencia con el diseño:** el motor neuronal de §5.4 corresponde al runtime C actual, con dos diferencias declaradas —tick-driven en lugar de event-driven, y precisión `double` en lugar de `float32` por defecto—; el frontend de §5.2 existe, pero su backend es un compilador a C y no el compilador a bytecode de §4.7. Las primitivas de memoria y sesión (§4.5) tienen contraparte ejecutable en la vía VM (snapshot, sesiones/transacciones, memoria y scripts sandboxeados, y su sintaxis en `.soma` compilando a esa VM); la vía C las rechaza explícitamente y remite a `soma vmrun`, porque su backend solo describe neuronas, sinapsis, redes y `launch`.

**Nota editorial:** `TESIS.docx` debe regenerarse desde este `.md` (pandoc) tras cada revisión; en caso de divergencia, manda este documento.

---

# 6. Metodología de evaluación

## 6.1 Enfoque

La evaluación sigue el ciclo de *design science*: el artefacto (Soma) se evalúa contra preguntas formuladas antes de construirlo. Se combinan benchmarks sintéticos controlados, comparación contra líneas base y pruebas de seguridad. Los umbrales se fijan en la fase F0 y se congelan antes de observar resultados (preregistro), para evitar el ajuste de métricas a posteriori.

## 6.2 Correspondencia entre preguntas, experimentos y métricas

| Pregunta | Hipótesis | Experimento | Métrica principal |
|---|---|---|---|
| RQ1 viabilidad | H1 | E1 (integridad de sesión), E2 (recuperación) | Recuperabilidad tras cierre y tras fallo simulado |
| RQ2 memoria | H2 | E2 (memoria sintética), E3 (retención), E4 (consolidación) | recall@k, nDCG, curva de retención |
| RQ3 plasticidad | H2 | E4 (interferencia), E5 (habilidad) | Backward transfer, olvido catastrófico |
| RQ4 rendimiento | H3 | E6 (latencia y escala) | p50/p95/p99 de tick y recuperación |
| Seguridad (transversal) | H4 | E7 (fuzzing y sandbox) | Escapes exitosos, crashes |

## 6.3 Benchmarks

**B1. Memoria episódica sintética (E2).** Se generan $10^4$ eventos con texto, embedding, marca temporal y etiquetas, y un conjunto de consultas con distractores léxicos (mismo tema, distinto evento) y semánticos (paráfrasis). Se mide recall@k, precision@k, MRR y nDCG.

**B2. Retención a largo plazo (E3).** Se simulan 90 días de uso con consultas repetidas a intervalos y sin volver a exponer el material. Se comparan tres políticas: sin consolidación, consolidación simple y consolidación con replay diverso. La métrica es la tasa de recuperación a 30, 60 y 90 días.

**B3. Interferencia y olvido catastrófico (E4).** Secuencia de tres tareas A→B→C sobre el mismo cuerpo. Se mide el rendimiento en A después de aprender C (backward transfer) y la retención de B. Se comparan: aprendizaje sin protección, regularización tipo EWC y replay.

**B4. Habilidad procedimental (E5).** En la sesión 1 se aprende un script (por ejemplo, "asociar estímulo con respuesta") y se guarda como memoria procedimental. En la sesión 5, sin contexto previo, se recupera y se ejecuta. Se mide tasa de éxito, número de intentos y errores.

**B5. Latencia y escalabilidad (E6).** Barridos factoriales: neuronas $10^3$–$10^6$, sinapsis $10^4$–$10^7$, engramas $10^3$–$10^6$, sesiones concurrentes 1–16. Se mide p50/p95/p99, RSS y tamaño de la base de datos.

**B6. Correctitud del simulador.** Comparación numérica de LIF y STDP contra Brian2 con las mismas ecuaciones y parámetros, en float64. Métricas: error relativo máximo del potencial de membrana y de la tasa de disparo; tolerancia objetivo $10^{-4}$. Las diferencias por orden de actualización se documentan.

**B7. Seguridad (E7).** Fuzzing del lexer/parser/compilador con libFuzzer y un corpus semilla; batería de pruebas negativas de sandbox (apertura de archivos, sockets, `fork`, lectura de memoria fuera de rango, agotamiento de recursos); análisis estático con sanitizers (ASan, UBSan) y valgrind.

## 6.4 Protocolo experimental

- **Repeticiones:** 30 semillas por configuración; medianas e intervalos de confianza bootstrap al 95 %.
- **Hardware documentado:** CPU, RAM, disco y versión del sistema operativo.
- **Ablaciones:** (a) solo texto; (b) solo vector; (c) híbrida sin saliencia ni recencia; (d) híbrida completa; (e) con y sin consolidación; (f) con y sin olvido; (g) LIF vs. red de tasa; (h) sandbox activado o desactivado.
- **Líneas base:** RAG plano sobre la misma base; Brian2 con memoria externa mínima; un modelo conceptual de ACT-R para la comparación procedimental.
- **Estadística:** pruebas no paramétricas (Wilcoxon, Mann–Whitney), tamaño del efecto (delta de Cliff) y corrección por comparaciones múltiples.

## 6.5 Métricas y criterios de éxito

Los umbrales son **provisionales** y se calibran en F0; se listan para hacer explícito qué contaría como éxito.

| Métrica | Definición | Umbral provisional |
|---|---|---|
| recall@5 | Fracción de consultas cuyo engrama relevante está en el top 5 | ≥ 0.80 con $10^4$ engramas |
| nDCG@10 | Calidad del orden completo | ≥ 0.75 |
| Retención a 30 días | Recuperación vs. la inmediata | ≥ 0.90 |
| Backward transfer | Cambio de rendimiento en A tras C | ≥ −0.10 |
| p95 tick | Tiempo de 1 tick, $10^4$ neuronas | < 1 ms |
| p95 recuperación | Tiempo de `recuperar`, $10^4$ engramas | < 50 ms |
| Determinismo | Hash de estado tras N ticks, misma semilla | 100/100 idénticos |
| Escapes de sandbox | Pruebas negativas exitosas | 0 en la batería B7 |

## 6.6 Líneas base

1. **RAG plano:** mismo almacén, recuperación solo vectorial, sin consolidación, sin plasticidad.
2. **Simulador + memoria externa:** Brian2 para la red y un archivo/SQL mínimo para la memoria, sin lenguaje.
3. **Arquitectura cognitiva:** comparación cualitativa y, donde sea posible, cuantitativa con ACT-R.

## 6.7 Amenazas a la validez

- **De constructo:** recall@k no mide "inteligencia" ni comprensión; se declara que mide calidad de memoria.
- **Interna:** los benchmarks sintéticos pueden favorecer el diseño; se complementan con B4 (habilidad) y con datos reales anonimizados si se obtienen.
- **Externa:** una sola máquina y un solo dominio; los resultados no se generalizan sin replicación.
- **De conclusión:** múltiples comparaciones y muestras pequeñas; se corrigen y se reportan intervalos.

## 6.8 Aspectos éticos de la experimentación

Todos los datos son sintéticos o anonimizados con consentimiento. No hay sujetos humanos. Si se usaran memorias de usuarios reales, se aplicarían minimización, cifrado, retención limitada y derecho al borrado.

---

# 7. Contribuciones esperadas y discusión

## 7.1 Aportes teóricos

La tesis formaliza un *cuerpo neuronal persistente* como estado $(W, M, C, \theta)$ con invariantes verificables, y una taxonomía operativa de memoria que distingue tipos por persistencia, mutabilidad, consulta y decaimiento. Esto permite comparar sistemas que hoy se describen con vocabularios incompatibles ("agente", "memoria", "contexto") y discutir la identidad de un cuerpo a través de sesiones sin recurrir a metáforas.

## 7.2 Aportes prácticos

Un lenguaje ejecutable, un esquema de datos con invariantes, un sandbox con capacidades y un prototipo abierto. Aunque el prototipo falle en alguna hipótesis, la especificación y los benchmarks quedan como contribución reutilizable.

## 7.3 Aportes científicos

Soma permite poner a prueba en silico hipótesis de la teoría de sistemas de aprendizaje complementarios (McClelland et al., 1995; Kumaran et al., 2016): qué se aprende rápido, qué se consolida lento, qué se olvida y por qué. La memoria relacional hace explícito el sustrato que esas teorías postulan.

## 7.4 Aportes de gobernanza

La memoria persistente plantea preguntas sobre privacidad, consentimiento y derecho al olvido que el diseño puede resolver técnicamente: `olvidar` como operación del lenguaje, auditoría append-only, retención configurable. La tesis no afirma que un cuerpo sea consciente ni que tenga intereses; la cuestión se deja explícitamente fuera del alcance (§1.7) y solo se discute en §8.3.

## 7.5 Límites de la contribución

Soma no demuestra inteligencia general, no escala a un cerebro humano y no sustituye a la neurociencia experimental. Su valor es arquitectónico y metodológico: un marco ejecutable para estudiar memoria y plasticidad integradas.

---

# 8. Riesgos, limitaciones y ética

## 8.1 Riesgos técnicos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Recuperación pobre | Media | Alto | Recuperación híbrida, validación temprana, ablaciones |
| Inestabilidad de la plasticidad | Alta | Medio | Homeostasis, clipping de pesos, tests numéricos |
| Latencia insuficiente | Media | Alto | Kernels nativos, perfilado, presupuesto por operación |
| Crecimiento sin control de la BD | Alta | Medio | Olvido pasivo, archivo, cuotas por cuerpo |
| Corrupción de estado | Baja | Alto | WAL, transacciones, backups verificados |
| Escape del sandbox | Media | Alto | Proceso aislado, capacidades, fuzzing, pruebas negativas |
| Alcance infinito del proyecto | Alta | Alto | Hitos, criterios de corte y pivote (§8.4) |

## 8.2 Limitaciones teóricas

La capacidad sináptica es finita y sujeta a interferencia (Fusi et al., 2005; Benna y Fusi, 2016); las memorias asociativas tienen capacidad limitada (Hopfield, 1982); la búsqueda vectorial aproximada no garantiza exactitud (Malkov y Yashunin, 2018). Además, el "problema duro" de la conciencia y la cuestión de la experiencia subjetiva quedan fuera del alcance: esta tesis trata de memoria, plasticidad y persistencia, no de subjetividad.

## 8.3 Ética

- **Privacidad y protección de datos.** Memorias persistentes de terceros exigen minimización, finalidad explícita, cifrado, control de acceso y borrado efectivo (Reglamento UE 2016/679). `olvidar` debe eliminar vector, texto, enlaces y cachés, y dejar solo lo mínimo legalmente retenido en auditoría.
- **Consentimiento.** Registrar quién alimentó la memoria y con qué consentimiento.
- **Doble uso.** Un cuerpo persistente puede vigilar o manipular; las capacidades del sandbox y la transparencia del log reducen el riesgo pero no lo eliminan.
- **Antropomorfismo.** El documento evita atribuir experiencia mental a Soma; "memoria", "olvido" y "sueño" son términos funcionales.
- **Licencias.** Código abierto (MIT provisional) y especificación abierta (CC BY 4.0) para permitir replicación.
- **Integridad científica.** Preregistro, resultados negativos publicados y código reproducible.

## 8.4 Criterios de pivote o corte

- Si H2 (retención) no se cumple: reorientar la tesis al estudio comparativo de políticas de consolidación, que sigue siendo un aporte válido.
- Si H3 (rendimiento) no se cumple: reducir el alcance del motor neuronal y priorizar la capa de memoria, o migrar kernels críticos a Rust/GPU como trabajo futuro.
- Si H4 (seguridad) no se cumple: sustituir el sandbox en proceso por aislamiento con contenedor y revisión humana obligatoria de scripts.

---

# 9. Plan de trabajo

## 9.1 Cronograma de 44 semanas

| Fase | Semanas | Actividades | Entregable |
|---|---|---|---|
| F0 Especificación | 1–4 | Gramática, semántica, esquema, preregistro | Especificación v1.0 + repo |
| F1 Memoria y sesiones | 5–12 | Lexer/parser/VM mínima, capa SQL, recuperación, sesiones | Prototipo M1 |
| F2 Motor neuronal | 13–20 | LIF, STDP, homeostasis, integración con memoria | Prototipo M2 |
| F3 Consolidación y scripts | 21–28 | Replay, olvido, scripts versionados, sandbox | Prototipo M3 |
| F4 Experimentación | 29–36 | B1–B7, ablaciones, análisis | Informe de resultados |
| F5 Escritura y defensa | 37–44 | Redacción, revisión, depósito, defensa | Tesis final |

## 9.2 Hitos

- **M1 (semana 12):** un cuerpo guarda y recupera episodios entre dos sesiones distintas.
- **M2 (semana 20):** una red LIF con STDP aprende una asociación y su validación contra Brian2 pasa la tolerancia.
- **M3 (semana 28):** consolidación, olvido y ejecución sandbox de un script recuperado de la BD.
- **M4 (semana 36):** todos los benchmarks ejecutados y preregistrados, con resultados positivos o negativos.
- **M5 (semana 44):** tesis depositada.

## 9.3 Recursos

Un equipo Linux con CPU moderna (8–16 núcleos), 32 GB de RAM y disco SSD; compilador C11, SQLite, Python para embeddings; una persona investigadora. Coste material bajo; el recurso escaso es el tiempo y la calidad de la evaluación.

## 9.4 Dependencias y contingencias

La única dependencia externa fuerte es el modelo de embeddings (substituible por un cálculo local trivial o por un proveedor distinto). Si falla la integración SQLite + vectores, se usa una tabla de vectores en disco con índice propio como plan B.

## 9.5 Difusión

Repositorio abierto con especificación y código; un preprint; presentación en un congreso de neurociencia computacional o de lenguajes (IJCNN, ICDL, NeSy, BICA o un taller de lenguajes de dominio específico); y la tesis.

---

# 10. Conclusiones

Esta tesis propone Soma, un lenguaje interpretado para construir cuerpos neuronales persistentes cuyo estado es una base de datos relacional. La intuición central es que la persistencia, la memoria y el olvido deben ser propiedades del lenguaje, no aplicaciones que lo rodean. El anteproyecto desarrolla la teoría (modelo formal, semántica, taxonomía de memoria, plasticidad), el diseño del lenguaje, la arquitectura con un esquema de datos e invariantes, una metodología de evaluación preregistrada, los riesgos y un plan de doce meses.

El valor del trabajo no depende de que todas las hipótesis se confirmen. Si H2 falla, queda un estudio comparativo de consolidación; si H3 falla, queda una especificación y un banco de pruebas; si H4 falla, queda un requisito de seguridad demostrado. En todos los casos, el resultado es un marco ejecutable para hacer preguntas que hoy se responden con metáforas.

---

# Apéndices

## Apéndice A. Gramática EBNF completa (Soma 0.1)

```ebnf
(* Soma 0.1 - gramática completa *)

programa        = { declaracion } EOF ;

declaracion     = declaracion_cerebro
                | declaracion_cuerpo
                | declaracion_neurona
                | declaracion_sinapsis
                | declaracion_funcion
                | declaracion_script
                | sentencia_import
                | sentencia ;

declaracion_cerebro = "cerebro" IDENT "{" { seccion_cerebro } "}" ;
seccion_cerebro = bloque_capas | bloque_conexiones | bloque_parametros ;
bloque_capas    = "capas" ":" { capa } ;
capa            = IDENT ":" ENTERO "x" IDENT [ "(" [ lista_args ] ")" ] ;
bloque_conexiones = "sinapsis" ":" { conexion } ;
conexion        = IDENT "->" IDENT ":" IDENT "(" [ lista_args ] ")" ;
bloque_parametros = "parametros" ":" { IDENT "=" expresion } ;

declaracion_cuerpo = "cuerpo" IDENT "{" { miembro_cuerpo } "}" ;
miembro_cuerpo  = "red" ":" IDENT
                | "memoria" ":" lista_tipos
                | "ciclo" ":" bloque
                | "parametros" ":" { IDENT "=" expresion } ;
lista_tipos     = IDENT { "+" IDENT } ;

declaracion_neurona = "neurona" IDENT [ "(" [ lista_args ] ")" ] bloque ;
declaracion_sinapsis = "sinapsis" IDENT "->" IDENT [ ":" IDENT "(" [ lista_args ] ")" ] ;
declaracion_funcion = "fn" IDENT "(" [ lista_params ] ")" bloque ;
lista_params    = param { "," param } ;
param           = IDENT [ ":" IDENT ] [ "=" expresion ] ;
declaracion_script = "script" IDENT bloque ;
sentencia_import = "import" IDENT [ "como" IDENT ] ;

bloque          = "{" { sentencia } "}" ;
sentencia       = sentencia_asignacion | sentencia_si | sentencia_mientras
                | sentencia_para | sentencia_retorna | sentencia_recordar
                | sentencia_olvidar | sentencia_consolidar | sentencia_excitar
                | sentencia_pensar | sentencia_transaccion | sentencia_imprimir
                | sentencia_expresion ;

sentencia_asignacion = [ "var" ] IDENT "=" expresion ;
sentencia_si    = "si" expresion bloque [ "sino" ( bloque | sentencia_si ) ] ;
sentencia_mientras = "mientras" expresion bloque ;
sentencia_para  = "para" IDENT "en" expresion bloque ;
sentencia_retorna = "retorna" [ expresion ] ;
sentencia_recordar = "recordar" expresion [ "como" IDENT ] [ "saliencia" "=" expresion ] ;
sentencia_olvidar = "olvidar" expresion ;
sentencia_consolidar = "consolidar" [ "(" [ expresion ] ")" ] ;
sentencia_excitar = "excitar" expresion "con" expresion ;
sentencia_pensar = "pensar" ENTERO ;
sentencia_transaccion = "en_transaccion" bloque ;
sentencia_imprimir = "imprimir" "(" [ lista_args ] ")" ;
sentencia_expresion = expresion ;

expresion       = asignacion ;
asignacion      = logica_o [ "=" asignacion ] ;
logica_o        = logica_y { "o" logica_y } ;
logica_y        = igualdad { "y" igualdad } ;
igualdad        = comparacion { ( "==" | "!=" ) comparacion } ;
comparacion     = suma { ( "<" | "<=" | ">" | ">=" ) suma } ;
suma            = producto { ( "+" | "-" ) producto } ;
producto        = unario { ( "*" | "/" | "%" ) unario } ;
unario          = ( "-" | "no" ) unario | potencia ;
potencia        = primario [ "**" unario ] ;
primario        = ENTERO | DECIMAL | TEXTO | "verdadero" | "falso" | "nulo"
                | IDENT [ "(" [ lista_args ] ")" ]
                | "(" expresion ")"
                | primario "[" expresion "]"
                | primario "." IDENT
                | lista | diccionario ;
lista           = "[" [ lista_args ] "]" ;
diccionario     = "{" [ par { "," par } ] "}" ;
par             = expresion ":" expresion ;
lista_args      = argumento { "," argumento } ;
argumento       = [ IDENT "=" ] expresion ;

IDENT           = letra { letra | digito | "_" } ;
letra           = "a".."z" | "A".."Z" | "_" ;
digito          = "0".."9" ;
ENTERO          = digito { digito } ;
DECIMAL         = ENTERO "." ENTERO [ ( "e" | "E" ) [ "+" | "-" ] ENTERO ] ;
TEXTO           = '"' { caracter_texto | escape } '"' ;
escape          = "\\" ( "n" | "t" | '"' | "\\" ) ;
comentario      = "#" { caracter_comentario } salto ;
```

## Apéndice B. Esquema SQL completo (SQLite, v1)

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;

CREATE TABLE schema_migrations (
  version     INTEGER PRIMARY KEY,
  aplicada_en TEXT NOT NULL
);

-- INV6: evolución de esquema explícita

CREATE TABLE brains (
  id            TEXT PRIMARY KEY,
  nombre        TEXT NOT NULL,
  version       INTEGER NOT NULL DEFAULT 1,   -- bloqueo optimista (INV4)
  dim_embedding INTEGER NOT NULL CHECK (dim_embedding BETWEEN 8 AND 4096),
  creado_en     TEXT NOT NULL,
  actualizado_en TEXT NOT NULL
);

CREATE TABLE bodies (
  id            TEXT PRIMARY KEY,
  brain_id      TEXT NOT NULL REFERENCES brains(id),
  nombre        TEXT NOT NULL,
  programa      TEXT NOT NULL,
  hash_programa TEXT NOT NULL,
  activo        INTEGER NOT NULL DEFAULT 1 CHECK (activo IN (0,1)),
  UNIQUE (brain_id, nombre)
);

CREATE TABLE layers (
  id         INTEGER PRIMARY KEY,
  brain_id   TEXT NOT NULL REFERENCES brains(id) ON DELETE CASCADE,
  nombre     TEXT NOT NULL,
  n_neuronas INTEGER NOT NULL CHECK (n_neuronas > 0),
  modelo     TEXT NOT NULL DEFAULT 'LIF',
  params_json TEXT NOT NULL DEFAULT '{}',
  UNIQUE (brain_id, nombre)
);

CREATE TABLE neurons (
  id         INTEGER PRIMARY KEY,
  layer_id   INTEGER NOT NULL REFERENCES layers(id) ON DELETE CASCADE,
  indice     INTEGER NOT NULL,
  params_json TEXT NOT NULL DEFAULT '{}',
  UNIQUE (layer_id, indice)
);

CREATE TABLE synapses (
  id         INTEGER PRIMARY KEY,
  brain_id   TEXT NOT NULL REFERENCES brains(id) ON DELETE CASCADE,
  pre        INTEGER NOT NULL REFERENCES neurons(id) ON DELETE CASCADE,
  post       INTEGER NOT NULL REFERENCES neurons(id) ON DELETE CASCADE,
  peso       REAL NOT NULL DEFAULT 0.0,
  retardo_ms REAL NOT NULL DEFAULT 1.0 CHECK (retardo_ms >= 0),
  regla      TEXT NOT NULL DEFAULT 'STDP',
  params_json TEXT NOT NULL DEFAULT '{}',
  UNIQUE (pre, post)
);
CREATE INDEX idx_synapses_post  ON synapses(post);
CREATE INDEX idx_synapses_brain ON synapses(brain_id);

-- INV1: engramas con tipo, saliencia y procedencia
CREATE TABLE engrams (
  id            INTEGER PRIMARY KEY,
  brain_id      TEXT NOT NULL REFERENCES brains(id) ON DELETE CASCADE,
  tipo          TEXT NOT NULL CHECK (tipo IN
                 ('episodica','semantica','procedimental','asociativa','identidad','emocional')),
  contenido     TEXT NOT NULL,
  saliencia     REAL NOT NULL DEFAULT 0.5 CHECK (saliencia BETWEEN 0 AND 1),
  creado_en     TEXT NOT NULL,
  ultimo_acceso TEXT,
  veces_acceso  INTEGER NOT NULL DEFAULT 0,
  archivado     INTEGER NOT NULL DEFAULT 0 CHECK (archivado IN (0,1)),
  procedencia   TEXT,
  meta_json     TEXT NOT NULL DEFAULT '{}'
);
CREATE INDEX idx_engrams_brain_tipo ON engrams(brain_id, tipo);
CREATE INDEX idx_engrams_saliencia  ON engrams(saliencia DESC);

CREATE VIRTUAL TABLE engrams_fts USING fts5(
  contenido, content='engrams', content_rowid='id'
);

CREATE TABLE engram_links (
  origen    INTEGER NOT NULL REFERENCES engrams(id) ON DELETE CASCADE,
  destino   INTEGER NOT NULL REFERENCES engrams(id) ON DELETE CASCADE,
  peso      REAL NOT NULL DEFAULT 0.5 CHECK (peso BETWEEN 0 AND 1),
  creado_en TEXT NOT NULL,
  PRIMARY KEY (origen, destino)
);

-- Vectores (sqlite-vec):
-- CREATE VIRTUAL TABLE engram_vectors USING vec0(
--   engrama_id INTEGER PRIMARY KEY,
--   embedding  FLOAT[384]
-- );
-- INV1: la dimensión debe coincidir con brains.dim_embedding

-- INV5: scripts inmutables y versionados
CREATE TABLE scripts (
  id       INTEGER PRIMARY KEY,
  brain_id TEXT NOT NULL REFERENCES brains(id) ON DELETE CASCADE,
  nombre   TEXT NOT NULL,
  UNIQUE (brain_id, nombre)
);

CREATE TABLE script_versions (
  id           INTEGER PRIMARY KEY,
  script_id    INTEGER NOT NULL REFERENCES scripts(id) ON DELETE CASCADE,
  version      INTEGER NOT NULL,
  fuente       TEXT NOT NULL,
  bytecode     BLOB,
  hash         TEXT NOT NULL UNIQUE,
  padre_hash   TEXT,
  procedencia  TEXT,
  capacidades_json TEXT NOT NULL DEFAULT '[]',
  aprobado     INTEGER NOT NULL DEFAULT 0 CHECK (aprobado IN (0,1)),
  creado_en    TEXT NOT NULL,
  UNIQUE (script_id, version)
);

CREATE TABLE sessions (
  id            TEXT PRIMARY KEY,
  brain_id      TEXT NOT NULL REFERENCES brains(id),
  inicio        TEXT NOT NULL,
  fin           TEXT,
  estado        TEXT NOT NULL DEFAULT 'abierta'
                 CHECK (estado IN ('abierta','cerrada','abortada')),
  version_inicio INTEGER NOT NULL,
  pid           INTEGER,
  host          TEXT
);
CREATE INDEX idx_sessions_brain ON sessions(brain_id, estado);

-- INV3: log append-only de recuperaciones
CREATE TABLE recalls (
  id             INTEGER PRIMARY KEY,
  session_id     TEXT NOT NULL REFERENCES sessions(id),
  consulta       TEXT NOT NULL,
  limite         INTEGER NOT NULL,
  candidatos_json TEXT NOT NULL,
  elegidos_json  TEXT NOT NULL,
  usado          INTEGER NOT NULL DEFAULT 0 CHECK (usado IN (0,1)),
  ts             TEXT NOT NULL
);
CREATE INDEX idx_recalls_session ON recalls(session_id, ts);

CREATE TABLE consolidations (
  id          INTEGER PRIMARY KEY,
  brain_id    TEXT NOT NULL REFERENCES brains(id),
  session_id  TEXT REFERENCES sessions(id),
  entradas    INTEGER NOT NULL,
  fusiones    INTEGER NOT NULL,
  promociones INTEGER NOT NULL,
  podas       INTEGER NOT NULL,
  ts          TEXT NOT NULL,
  detalle_json TEXT NOT NULL DEFAULT '{}'
);

CREATE TABLE metrics (
  id         INTEGER PRIMARY KEY,
  session_id TEXT REFERENCES sessions(id),
  nombre     TEXT NOT NULL,
  valor      REAL NOT NULL,
  unidad     TEXT,
  ts         TEXT NOT NULL
);

CREATE TABLE audit_log (
  id          INTEGER PRIMARY KEY,
  ts          TEXT NOT NULL,
  session_id  TEXT,
  actor       TEXT NOT NULL,       -- usuario | hash de script | sistema
  accion      TEXT NOT NULL,
  objeto      TEXT,
  detalle_json TEXT NOT NULL DEFAULT '{}'
);
```

**Invariantes del esquema.** I1: toda sinapsis referencia neuronas existentes (claves foráneas). I2: los pesos se acotan en el runtime y los parámetros en `CHECK`. I3: la dimensión de embedding es única por cerebro. I4: una sesión abierta por cerebro y proceso. I5: `script_versions` es inmutable (sin `UPDATE`; solo `INSERT`). I6: `recalls` y `audit_log` son append-only (sin `UPDATE` ni `DELETE` salvo retención legal). I7: `consolidations` se escribe en la misma transacción que sus cambios en `engrams`. I8: la memoria de trabajo es un invariante de runtime, no una tabla.

## Apéndice C. Programa de ejemplo extendido

```soma
# Cuerpo que aprende una asociación, guarda la habilidad
# y la recupera en otra sesión.

cerebro Asociativo {
  capas {
    entrada:   64 x Sensorial(linear)
    oculta:   256 x LIF(tau = 20ms, theta = 1.0)
    salida:    16 x LIF(tau = 20ms, theta = 1.0)
  }
  sinapsis {
    entrada -> oculta: Hebbiana(lr = 0.02, max = 1.0)
    oculta  -> salida: STDP(ventana = 20ms)
  }
}

script asociar {
  fn aprender(clave, valor) {
    excitar Asociativo.entrada con codificar(clave)
    pensar 40
    respuesta = decodificar(Asociativo.salida)
    si respuesta == valor {
      recordar clave + "=" + valor como semantica saliencia = 0.8
    } sino {
      recordar clave + "?" + respuesta como episodica saliencia = 0.3
    }
  }
}

cuerpo Pupilo {
  red: Asociativo
  memoria: episodica + semantica + procedimental
  ciclo: {
    si hay_entrada() {
      clave = leer_entrada()
      h = recuperar_script("asociar", version = "ultima")
      ejecutar h, clave, esperado(clave)
      consolidar(5)
    }
  }
}

# --- Sesión 1 ---
sesion = abrir_sesion("pupilo-01")
cargar_cuerpo("Pupilo")
guardar_script("asociar", fuente_de(asociar), capacidades = ["db:read"])
ejecutar recuperar_script("asociar"), "rojo", "calor"
cerrar_sesion()

# --- Sesión 5, semanas después ---
sesion = abrir_sesion("pupilo-01")
cargar_cuerpo("Pupilo")
h = recuperar_script("asociar", version = "ultima")   # memoria procedimental
ejecutar h, "rojo", "calor"                            # la habilidad persiste
r = recuperar("rojo", limite = 3)                      # la memoria semántica persiste
imprimir(r)
cerrar_sesion()
```

## Apéndice D. Glosario

- **Cuerpo neuronal:** unidad persistente con red, memoria, interfaz y ciclo; el objeto central del lenguaje.
- **Cerebro estructural:** neuronas, sinapsis, pesos y reglas de plasticidad.
- **Engrama:** unidad de memoria almacenada (texto, vector, saliencia, metadatos).
- **Saliencia:** prioridad relativa de un recuerdo, usada en recuperación y replay.
- **Consolidación:** transformación de episódico en semántico o procedimental mediante replay, resumen y fusión.
- **Replay:** reproducción selectiva de recuerdos para consolidar o entrenar.
- **Olvido catastrófico:** pérdida abrupta de conocimiento previo al aprender algo nuevo.
- **Interferencia:** degradación de la recuperación por memorias similares.
- **STDP:** plasticidad dependiente del tiempo entre spikes.
- **Homeostasis:** regulación de la actividad media de la red.
- **CSR:** formato de matriz dispersa por filas comprimidas.
- **Memoria de trabajo:** caché acotada de engramas activos.
- **Bytecode:** instrucciones intermedias ejecutadas por la VM.
- **Sandbox:** entorno aislado con capacidades limitadas.
- **Capacidad:** permiso explícito (por ejemplo `db:read`, `net`).
- **WAL:** diario de escritura anticipada de SQLite; permite atomicidad y recuperación.
- **MVCC:** control de concurrencia por versiones múltiples.
- **Embedding:** representación vectorial de contenido.
- **HNSW:** índice aproximado de vecinos más cercanos.
- **Sesión:** ejecución de un cuerpo entre apertura y cierre.

## Apéndice E. Bibliografía inicial

> Nota: lista de trabajo; el formato editorial y los datos exactos se verificarán antes de la entrega.

1. Anderson, J. R., Bothell, D., Byrne, M. D., Douglass, S., Lebiere, C., & Qin, Y. (2004). An integrated theory of the mind. *Psychological Review*, 111(4), 1036–1060.
2. Baars, B. J. (1988). *A Cognitive Theory of Consciousness*. Cambridge University Press.
3. Bekolay, T., Bergstra, J., Hunsberger, E., DeWolf, T., Stewart, T. C., Rasmussen, D., ... & Eliasmith, C. (2014). Nengo: a Python tool for building large-scale functional brain models. *Frontiers in Neuroinformatics*, 7, 48.
4. Benna, M. K., & Fusi, S. (2016). Computational principles of synaptic memory consolidation. *Nature Neuroscience*, 19(12), 1697–1706.
5. Bi, G.-Q., & Poo, M.-M. (1998). Synaptic modifications in cultured hippocampal neurons. *Journal of Neuroscience*, 18(24), 10464–10472.
6. Davies, M., et al. (2018). Loihi: A neuromorphic manycore processor with on-chip learning. *IEEE Micro*, 38(1), 82–99.
7. Diehl, P. U., & Cook, M. (2015). Unsupervised learning of digit recognition using spike-timing-dependent plasticity. *Frontiers in Computational Neuroscience*, 9, 99.
8. Franklin, S., & Madl, T. (2014). LIDA: A systems-level architecture for cognition, emotion, and learning. *IEEE Transactions on Autonomous Mental Development*, 6(1), 19–41.
9. Furber, S. B., Galluppi, F., Temple, S., & Plana, L. A. (2014). The SpiNNaker project. *Proceedings of the IEEE*, 102(5), 652–665.
10. Fusi, S., Drew, P. J., & Abbott, L. F. (2005). Cascade models of synaptically stored memories. *Neuron*, 45(4), 599–611.
11. Gerstner, W., & Kistler, W. M. (2002). *Spiking Neuron Models*. Cambridge University Press.
12. Gewaltig, M.-O., & Diesmann, M. (2007). NEST (NEural Simulation Tool). *Scholarpedia*, 2(4), 1430.
13. Goodman, D., & Brette, R. (2008). Brian: a simulator for spiking neural networks in Python. *Frontiers in Neuroinformatics*, 2, 5.
14. Graves, A., Wayne, G., & Danihelka, I. (2014). Neural Turing Machines. *arXiv:1410.5401*.
15. Hebb, D. O. (1949). *The Organization of Behavior*. Wiley.
16. Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). Design science in information systems research. *MIS Quarterly*, 28(1), 75–105.
17. Hipp, D. R., Kennedy, D., & Mistachkin, J. (2022). SQLite: Past, present, and future. *Proceedings of the VLDB Endowment*, 15(12), 3535–3547.
18. Hopfield, J. J. (1982). Neural networks and physical systems with emergent collective computational abilities. *PNAS*, 79(8), 2554–2558.
19. Izhikevich, E. M. (2003). Simple model of spiking neurons. *IEEE Transactions on Neural Networks*, 14(6), 1569–1572.
20. Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. *PNAS*, 114(13), 3521–3526.
21. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). What learning systems do intelligent agents need? Complementary learning systems theory updated. *Trends in Cognitive Sciences*, 20(7), 512–534.
22. Laird, J. E. (2012). *The Soar Cognitive Architecture*. MIT Press.
23. Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems*, 33.
24. Malkov, Y. A., & Yashunin, D. A. (2018). Efficient and robust approximate nearest neighbor search using hierarchical navigable small world graphs. *IEEE TPAMI*, 42(4), 824–836.
25. Markram, H., Lübke, J., Frotscher, M., & Sakmann, B. (1997). Regulation of synaptic efficacy by coincidence of postsynaptic APs and EPSPs. *Science*, 275(5297), 213–215.
26. McClelland, J. L., McNaughton, B. L., & O'Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex. *Psychological Review*, 102(3), 419–457.
27. Morrison, A., Diesmann, M., & Gerstner, W. (2008). Phenomenological models of synaptic plasticity based on spike timing. *Biological Cybernetics*, 98(6), 459–478.
28. Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I., & Gonzalez, J. E. (2023). MemGPT: Towards LLMs as operating systems. *arXiv:2310.08560*.
29. Reglamento (UE) 2016/679 del Parlamento Europeo y del Consejo, de 27 de abril de 2016 (RGPD).
30. Rolnick, D., Ahuja, A., Schwartz, J., Lillicrap, T., & Wayne, G. (2019). Experience replay for continual learning. *Advances in Neural Information Processing Systems*, 32.
31. Song, S., Miller, K. D., & Abbott, L. F. (2000). Competitive Hebbian learning through spike-timing-dependent synaptic plasticity. *Nature Neuroscience*, 3(9), 919–926.
32. Squire, L. R. (2004). Memory systems of the brain. *Neurobiology of Learning and Memory*, 82(3), 171–177.
33. Tulving, E. (1972). Episodic and semantic memory. En E. Tulving & W. Donaldson (Eds.), *Organization of Memory* (pp. 381–403). Academic Press.
34. Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.
35. Vitay, J., Dinkelbach, H. Ü., & Hamker, F. H. (2015). ANNarchy: a code generation approach to neural simulations on parallel hardware. *Frontiers in Neuroinformatics*, 9, 19.
36. Weston, J., Chopra, S., & Bordes, A. (2015). Memory networks. *ICLR*.
37. Zenke, F., & Ganguli, S. (2018). SuperSpike: Supervised learning in multilayer spiking neural networks. *Neural Computation*, 30(6), 1514–1541.

## Apéndice F. Matriz de trazabilidad

| Objetivo | Pregunta | Hipótesis | Experimento | Métrica | Capítulo |
|---|---|---|---|---|---|
| OE1 modelo formal | RQ1 | H1 | E1 | Recuperabilidad e integridad | 3, 5 |
| OE2 diseño del lenguaje | RQ2 | H1 | E1, E2 | Expresividad (ejemplos ejecutables), recall@k | 4, 6 |
| OE3 arquitectura | RQ4 | H3 | E6 | p95 tick, p95 recall, RSS | 5, 6 |
| OE4 prototipo | RQ1–RQ4 | H1–H4 | E1–E7 | Todos los anteriores | 5, 9 |
| OE5 evaluación | RQ2, RQ3 | H2 | E2–E5 | Retención, BWT, nDCG | 6 |
| OE6 reproducibilidad | — | — | Todos | Repositorio, semillas, datos | 9 |

## Apéndice G. Registro de decisiones (ADR)

| ID | Decisión | Alternativas | Motivo | Estado |
|---|---|---|---|---|
| D1 | Nombre de trabajo "Soma" | Synapse, Engrama, Neurica | Corto, único, con sentido biológico | Provisional |
| D2 | Sintaxis tipo Python | Lisp, sintaxis propia | Curva de aprendizaje baja | Aceptada |
| D3 | Implementación en C11 | Rust, C++, Python | Sinergy con SQLite, control, precedente CPython | Aceptada |
| D4 | VM de bytecode de pila | Tree-walking, VM de registros | Facilidad de depuración y portabilidad | Aceptada |
| D5 | SQLite en el MVP | PostgreSQL, archivos planos | Embebida, ACID, un archivo | Aceptada |
| D6 | Embeddings externos en el MVP | Modelo local embebido | Reduce el alcance inicial | Aceptada |
| D7 | Sandbox por proceso | En proceso, contenedor | Aislamiento razonable con bajo coste | Aceptada |
| D8 | Sin clases ni herencia | OOP | Simplicidad y composición | Aceptada |
| D9 | Scripts inmutables y versionados | Mutables | Auditoría y seguridad | Aceptada |
| D10 | Memoria de trabajo acotada, K = 128 | Ilimitada | INV2, evita el contexto creciente | Aceptada |
| D11 | Una transacción por sentencia de efecto | Por bloque, manual | Atomicidad simple y predecible | Aceptada |
| D12 | Licencias MIT + CC BY 4.0 | GPL, propietaria | Replicación y adopción | Provisional |
| D13 | Palabras clave en español (v0.1) | Inglés | Coherencia con la tesis | Revisable |

---

*Fin del documento. Versión 0.1 del anteproyecto.*

