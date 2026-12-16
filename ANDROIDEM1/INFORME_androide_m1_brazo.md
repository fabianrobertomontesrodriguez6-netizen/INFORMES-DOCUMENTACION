# Androide M1 — Brazo biomecánico: diseño, simulación y ensayos límite

**Proyecto:** Androide M1 (brazo derecho de referencia)
**Fecha:** 16 de diciembre de 2026
**Código y modelos:** `PROYECTOS/NEGOCIOS/Androide M1` (este informe vive en la
rama `documentacion-androide-m1` de INFORMES-DOCUMENTACION)

---

## 1. Objetivo

Diseñar y simular un brazo biomecánico con:

| Componente | Material | Función |
|---|---|---|
| Huesos | Ti-6Al-4V (titanio grado 5) | estructura rígida y biocompatible |
| Músculos | CFRP (fibra de carbono unidireccional/epoxi) | actuadores lineales de contracción |
| Piel | Kevlar 49 / epoxi | envoltura protectora de alta tenacidad |

y responder a las preguntas de ingeniería: **¿cuánta resistencia, fuerza,
temperatura y presión aguanta?**

---

## 2. Modelo y materiales

Dos segmentos (húmero y antebrazo) como tubos huecos de titanio recubiertos de
piel de Kevlar. Actuadores de CFRP en bíceps (flexor) y tríceps (extensor).

Propiedades usadas (valores de ingeniería de referencia):

| Material | Densidad (kg/m³) | E (GPa) | ν | Límite (MPa) |
|---|---|---|---|---|
| Ti-6Al-4V | 4430 | 114 | 0.34 | 880 (fluencia) / 950 (última) |
| CFRP (UD) | 1600 | 150 | 0.28 | 1500 (rotura a tracción) |
| Kevlar 49/epoxi | 1380 | 29 | 0.35 | 1380 (rotura a tracción) |

**Geometría (antebrazo):** L = 260 mm, r exterior = 14 mm, r interior = 9 mm,
piel de 2 mm. **Masa total del brazo (sin carga): 1.40 kg.**

---

## 3. Robótica: modelo cinematográfico (ROS 2)

El URDF `urdf/androide_m1_arm.urdf` se genera con las masas e inercias reales
(tubos huecos) y se valida con `check_urdf` de **ROS 2 Jazzy**:

```
robot name is: androide_m1_arm
---------- Successfully Parsed XML ---------------
root Link: base_link has 1 child(ren)
    child(1):  humero
        child(1):  antebrazo
            child(1):  mano
```

Cadena: `base_link` → hombro (fija) → húmero → **codo (revolute, eje Y,
0–150°)** → antebrazo → muñeca (fija) → mano. Esfuerzo máximo de la junta del
codo: 1890 N·m; amortiguamiento 0.8 N·m·s/rad.

> Gazebo no está instalado en esta máquina (solo las herramientas `gz`), por eso
> la dinámica se simula con el modelo propio en Python (§6) y la robótica se
> valida con ROS 2 + URDF.

---

## 4. FEM 3D: Gmsh + solver propio

**Malla (Gmsh 4.15, kernel OCC):** tubo de hueso + piel conformal, 5 330 nodos y
16 597 tetraedros (11 303 de hueso, 5 294 de piel), 15 990 grados de libertad.
Caras proximales empotradas (codo) y carga transversal en la muñeca.

**Solver:** Tet4 lineal de elasticidad 3D, CSR propio en NumPy + gradiente
conjugado con precondicionador de Jacobi (convergió en 4 157 iteraciones).
Se implementó sin SciPy sparse porque el SciPy de la máquina está compilado
contra otra versión de NumPy.

**Verificación (viga en voladizo 20×20×200 mm, 1000 N):**

| Malla | δ FEM / δ analítico | σ FEM / σ analítico |
|---|---|---|
| 10 mm | 0.487 | 0.785 |
| 5 mm | 0.821 | 0.893 |
| 2.5 mm | **0.947** | **0.979** |

El solver converge al analítico; el Tet4 lineal es ligeramente sobre-rígido en
flexión, como es conocido.

**Tensiones con 5 kg en la punta:** von Mises máxima de 5.47 MPa (hueso) y
8.82 MPa (piel); deflexión local máxima 0.72 mm.

---

## 5. Resultados de los ensayos límite

### 5.1 Resistencia

Escalando el FEM lineal hasta el fallo de cada material:

| Componente | Carga de fallo |
|---|---|
| Hueso (fluencia) | 804 kg |
| Piel Kevlar (rotura) | 783 kg |
| Actuador CFRP (al 60 % de rotura) | 75.5 kg |
| **Global (limitante)** | **75.5 kg (actuador)** |

**Factor de seguridad a 5 kg: 15.1.**

### 5.2 Fuerza máxima

| Magnitud | Valor |
|---|---|
| Bíceps CFRP (F_max) | 54 000 N (900 MPa de tensión) |
| Tríceps CFRP (F_max) | 63 000 N |
| Flexión en la mano | 7 269 N (~741 kg) |

### 5.3 Temperatura máxima

| Límite | Valor |
|---|---|
| CFRP (epoxi) | 120 °C |
| Kevlar | 150 °C |
| Titanio | 315 °C |
| **Máxima de servicio** | **120 °C (limita el epoxi del CFRP)** |

Área disipativa 277 cm², h = 10 W/m²K → **potencia máxima disipable 26.4 W**.
Sosteniendo 5 kg flexionando a 0.15 m/s (≈55 W mecánicos, pérdidas ≈82 W) el
incremento es ΔT ≈ 295 K → **320 °C, por encima del límite**: solo admite
operación intermitente (ráfagas) o refrigeración forzada.

### 5.4 Presión máxima

| Elemento | Presión |
|---|---|
| Hueso, estallido por presión interna (Lamé, pared gruesa) | 365 MPa |
| Piel Kevlar, estallido | 184 MPa |
| Músculo CFRP (McKibben), rotura | 143 MPa |
| Músculo, presión de trabajo | 0.36 MPa |
| Colapso del hueso por presión externa | 1468 MPa |
| **Limitante** | **143 MPa (músculo)** |

---

## 6. Dinámica y modal

**Flexión de codo 0° → 90° con control PD** (2 kg en la mano, dt = 2 ms):
alcanza 89° en ≈0.35 s, se estabiliza en 87.3° a los 2 s, sin sobreimpulso
relevante; fuerza máxima del músculo en régimen ≈163 N.

**Análisis modal del antebrazo (voladizo):** frecuencia fundamental de 324 Hz
descargado, 230 Hz con 2 kg y 174 Hz con 5 kg. Muy por encima de la banda de
control (unos pocos Hz), así que no hay acoplamiento con el controlador.

---

## 7. Lectura de ingeniería

1. La estructura (titanio + Kevlar) está muy sobredimensionada para cargas
   humanas: aguanta centenares de kg antes de fallar.
2. El cuello de botella es el **actuador CFRP**: 75.5 kg de carga de fallo
   (con margen del 60 % de rotura). Es donde debe concentrarse el diseño.
3. El límite térmico es real: el epoxi del CFRP fija el techo en 120 °C y la
   envuelta solo disipa ~26 W en convección natural. La operación sostenida con
   carga exige refrigeración o servicio intermitente.
4. La presión no es un límite práctico (143 MPa en el músculo frente a las
   presiones de trabajo de ~0.4–1 MPa).

---

## 8. Limitaciones

- Tet4 lineal: sobre-rígido en flexión (≈5 % de error con la malla de 2.5 mm);
  suficiente para órdenes de magnitud y comparativas.
- El modelo de actuador CFRP es un cable tensil, no un músculo con histéresis.
- Temperatura y presión son modelos analíticos de régimen estacionario.
- Sin ensayos experimentales.

---

## 9. Reproducibilidad

```bash
cd "PROYECTOS/NEGOCIOS/Androide M1"
python3 src/main.py      # simulación base (estática, dinámica, modal, SVG)
python3 src/limits.py    # ensayos límite (FEM Gmsh + Tet4 propio)
python3 src/make_urdf.py # genera y valida el URDF con check_urdf (ROS 2)
python3 src/test_viga.py # verificación del solver contra la viga analítica
```

Salidas en `results/`: `estatica.csv`, `dinamica.csv`, `resumen.json`,
`limites.json`, `limites_resumen.svg`, `brazo_poses.svg`,
`dinamica_flexion.svg`, `factores_seguridad.svg`.
