# INFORMES-DOCUMENTACION — Biblioteca general de documentación

Repositorio central de documentación de **todos mis proyectos de investigación
y desarrollo**. Aquí vivo el papel de cada proyecto: sus tesis, informes,
papers, notas técnicas y el registro de avances. El código de cada proyecto
sigue en su propio repositorio; este guarda su documentación.

## Qué se guarda aquí

- Tesis e informes de proyecto (`.md`, `.docx`, PDF).
- Papers y borradores para congresos/workshops.
- Documentación de diseño y arquitectura.
- Informes de resultados: benchmarks, experimentos y verificaciones.
- Notas de avance por sesión (qué se hizo, qué falló, qué sigue).

## Qué NO se guarda aquí

- Código fuente de los proyectos (vive en el repo de cada proyecto).
- Artefactos generados y binarios de build (CSV de salida, ejecutables, `build/`).
- Secretos, credenciales, tokens ni datos personales sensibles.
  ⚠️ Este repositorio es **público**: nada de lo subido puede ser privado.

## Estructura de ramas: una rama por proyecto

| Rama | Contenido |
|---|---|
| `main` (esta) | Portada de la biblioteca: este README y las convenciones. No lleva documentos de proyecto. |
| `documentacion-soma` | Documentos del proyecto **Soma** (tesis e informes del lenguaje de simulación neuronal). |
| `documentacion-androide-m1` | Documentos del proyecto **Androide M1** (brazo biomecánico: diseño, FEM y ensayos límite). |
| `documentacion-<proyecto>` | Futura rama de cada proyecto nuevo (p. ej. `documentacion-aris`). |

Cada proyecto tiene en local una carpeta `Documentos/` que es una copia de
este repositorio **en su propia rama**. Todo lo que se genera en esa carpeta
se versiona y se publica en su rama; las ramas de proyectos no se mezclan
entre sí.

## Cómo conectar un proyecto nuevo

1. Crear la rama del proyecto a partir de `main`:
   ```bash
   gh repo clone fabianrobertomontesrodriguez6-netizen/INFORMES-DOCUMENTACION
   ```
2. Dentro de la carpeta `Documentos/` de tu proyecto, trabajar sobre su rama
   (`documentacion-<proyecto>`, en minúsculas y con guiones) y publicar:
   ```bash
   git add -A && git commit -m "descripcion del avance" && git push
   ```
3. Actualizar la tabla de ramas de este README en `main`.

Si la carpeta `Documentos/` del proyecto ya tiene ficheros (caso Soma):
se inicializa ahí un repo propio, se crea/enlaza la rama del proyecto,
se commitea el contenido y se publica contra este repositorio.

## Convenciones

- **Un proyecto = una rama** `documentacion-<proyecto>`; nunca mezclar dos
  proyectos en la misma rama.
- `main` solo se toca para el README/convenciones.
- Commits descriptivos, en español, diciendo qué documento entra y por qué.
- Al crear una rama nueva, se añade a la tabla de este README (rama `main`).
- Antes de publicar: revisar que no entren secretos ni artefactos generados.

## Índice de proyectos

| Proyecto | Rama | Documentos |
|---|---|---|
| Soma (lenguaje de simulación neuronal, compila a C) | [`documentacion-soma`](https://github.com/fabianrobertomontesrodriguez6-netizen/INFORMES-DOCUMENTACION/tree/documentacion-soma) | Tesis e informes de Soma: modo `--spikes`, frontend `soma run` y retardo chemical |
