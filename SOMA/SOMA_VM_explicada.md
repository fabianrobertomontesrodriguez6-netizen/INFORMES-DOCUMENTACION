# La máquina virtual de Soma, explicada de principio a fin

Este documento explica cómo funciona por dentro la máquina virtual (VM) del lenguaje
Soma: qué hace, cómo lo hace y, sobre todo, por qué está hecha así. Está pensado para
alguien que sabe programar lo básico en Python y algo de C, pero que no conoce Soma, ni
las neuronas de spikes, ni el interior de SQLite. Al terminarlo deberías poder:

- seguir un programa `.soma` desde el texto hasta el último `printf`,
- leer cualquier parte de `src/runtime/vm.c` sabiendo dónde encaja,
- y cambiar la VM (añadir una instrucción, una función, una columna en la base de datos)
  sin romper lo que ya funciona.

Las funciones se citan con su fichero, por ejemplo `vm.c: vm_do_tick`. No se dan números
de línea porque cambian con cada edición: para encontrar una función, busca su nombre
(`grep -n "vm_do_tick" src/runtime/vm.c`). Todo lo que aquí se afirma está comprobado en
el código del repositorio en la rama `dialogo-aprende` (diciembre de 2026). Si algo no
cuadra con lo que ves, fíate del código y corrige este documento.

Está escrito para quien vaya a continuar Soma: no hace falta haber participado en su
construcción para entenderlo, solo leerlo con calma y probar los ejemplos.

Al final hay un glosario (sección 14). Si una palabra te frena (spike, STDP, engrama,
NaN), búscala allí.

---

## Índice

1. [Qué es la VM y por qué existe](#1-qué-es-la-vm-y-por-qué-existe)
2. [Un programa de punta a punta](#2-un-programa-de-punta-a-punta)
3. [El ensamblador de texto](#3-el-ensamblador-de-texto)
4. [El modelo de valores](#4-el-modelo-de-valores)
5. [El intérprete: `vm_run`](#5-el-intérprete-vm_run)
6. [El juego de instrucciones completo](#6-el-juego-de-instrucciones-completo)
7. [Cómo un `.soma` se convierte en ensamblador](#7-cómo-un-soma-se-convierte-en-ensamblador)
8. [La red neuronal dentro de la VM](#8-la-red-neuronal-dentro-de-la-vm)
9. [La memoria persistente (SQLite)](#9-la-memoria-persistente-sqlite)
10. [Errores](#10-errores)
11. [Cómo extender la VM sin romperla](#11-cómo-extender-la-vm-sin-romperla)
12. [Cómo comprobar que no has roto nada](#12-cómo-comprobar-que-no-has-roto-nada)
13. [Puntos delicados y rarezas conocidas](#13-puntos-delicados-y-rarezas-conocidas)
14. [Glosario](#14-glosario)
15. [Mapa rápido de funciones](#15-mapa-rápido-de-funciones)

---

## 1. Qué es la VM y por qué existe

### 1.1 Dos maneras de ejecutar un programa Soma

Soma es un lenguaje para describir neuronas y redes de neuronas y hacerlas funcionar. Un
programa `.soma` tiene dos partes:

- **Declaraciones**: qué neuronas hay (`neuron LIF { i_ext: 250pA }`), cómo se conectan
  (`synapse chemical { ... }`, `network { ... }`) y cómo se simula (`launch { dt 0.1 }`).
- **Cuerpo** (opcional): sentencias que se ejecutan una detrás de otra, como en Python:
  variables, `si`, `mientras`, funciones, textos, listas, memoria, aprendizaje...

Hay dos maneras de ejecutar un programa, llamadas «vías»:

| | Vía C (`soma run`) | Vía VM (`soma vmrun`) |
|---|---|---|
| Qué hace el frontend | genera un pequeño `main()` en C que rellena una estructura de configuración y llama a `sim_run_*` de `sim.c` | genera un texto de «ensamblador» que la VM interpreta instrucción a instrucción |
| Cuerpo del programa | lo rechaza con un error explícito | lo ejecuta |
| Memoria persistente (SQLite) | no | sí |
| Tamaño de red | grande (se han medido 100 000 neuronas) | una `network` declarada admite hasta 64 neuronas LIF; desde el cuerpo se pueden crear muchas más (tope: 100 000) |
| Velocidad | la más rápida | más lenta: interpreta |

La vía C sirve para **simular**: una configuración fija, una ejecución, un CSV de
resultados. La VM sirve para que el programa **viva**: que lea lo que le escribes, decida,
aprenda, recuerde en una base de datos lo que pasó y siga otro día donde lo dejó. Todo lo
que tiene que ver con conducta (diálogo, recompensa, crecimiento de la red, memoria) solo
existe en la VM.

**Por qué no una sola vía.** Las ecuaciones de neuronas y sinapsis son las mismas en las
dos (están en `neuron.c` y `synapse.c`, que ambas usan). Lo que cambia es quién controla
el tiempo. En la vía C el bucle de simulación es un bucle en C que no se puede
interrumpir. En la VM el programa decide cuándo avanza el tiempo (`pensar 1000`), qué
estímulo poner entre medias y qué hacer con el resultado. Para eso hace falta un
intérprete con estado: una pila, variables, saltos. Es lo que la tesis del proyecto llama
el «cuerpo» persistente (TESIS, §4.7 y §5.2).

### 1.2 Mapa de ficheros

```
src/soma/                    Frontend en Python (sin dependencias externas)
  lexer.py                   texto -> tokens
  parser.py                  tokens -> AST (ast_nodes.Program)
  ast_nodes.py               clases del AST: Neuron, Synapse, Expr, BodyStatement...
  vm_codegen.py              AST -> ensamblador de texto de la VM   <- vía VM
  codegen_c.py               AST -> main() en C                     <- vía C
  __main__.py                CLI: python3 -m src.soma check|run|vmrun

src/runtime/                 Runtime en C11
  vm.h                       interfaz pública de la VM y lista de opcodes comentada
  vm.c                       la VM entera: intérprete, red, memoria, sesiones, scripts,
                             textos, colecciones, recolector, ensamblador (~7 800 líneas)
  lexicon.c / lexicon.h      léxico español: lemas y sinónimos (para recuperar_similar
                             y parecido)
  neuron.c / neuron.h        ecuaciones por paso de los 5 modelos de neurona
  synapse.c / synapse.h      ecuaciones de sinapsis y plasticidad; syn_flush
  sim.c / sim.h              bucles de la vía C (neurona, par, red)
  main.c                     CLI del binario soma_sim (subcomandos vm, script-*, ...)

extensions/                  datos y extensiones que la VM carga en tiempo de ejecución
  vec0.so                    extensión sqlite-vec (índice vectorial), opcional
  lexico_es.bin              autómata de formas de palabras (léxico)
  sinonimos_es.txt           sinónimos generados
  sinonimos_extra_es.txt     sinónimos añadidos a mano

tests/test_vm.c              tests en C de la VM (se llaman todos desde main)
tests/test_frontend.py       tests de Python (unittest) que ejecutan .soma de verdad
examples/vm_*.txt, vm_*.soma ejemplos de la VM
docs/LENGUAJE.md             guía de uso del lenguaje
CLAUDE.md                    arquitectura y decisiones tomadas, por «olas» de trabajo
```

### 1.3 El recorrido de un programa

```mermaid
flowchart LR
    A[programa.soma] --> B[lexer.py<br/>tokens]
    B --> C[parser.py<br/>AST Program]
    C --> D[vm_codegen.py<br/>soma_vm_text]
    D --> E[ensamblador<br/>de texto]
    E -->|fichero temporal| F[soma_sim vm]
    F --> G[vm.c: vm_load_text<br/>VmInstr array]
    G --> H[vm.c: vm_create<br/>abre SQLite]
    H --> I[vm.c: vm_run<br/>bucle del intérprete]
    I --> J[stdout / base de datos]
```

En palabras:

1. `python3 -m src.soma vmrun programa.soma [db]` (`__main__.py: _cmd_vmrun`) lee el
   fichero y llama a `vm_codegen.py: soma_vm_text`.
2. `soma_vm_text` llama a `parser.py: parse_soma`, que usa el lexer y devuelve un
   `Program` (neuronas, sinapsis, redes, `launch`, funciones y cuerpo).
3. `soma_vm_text` recorre el `Program` y produce un texto, una instrucción por línea.
4. `_cmd_vmrun` escribe ese texto en un fichero temporal y ejecuta
   `build/soma_sim vm FICHERO [db]`. **Ojo:** usa el binario ya compilado. Si cambias el
   código C y no haces `make`, estarás probando el binario viejo.
5. En C, `main.c: cmd_vm_impl` lee el fichero, lo ensambla con `vm.c: vm_load_text`
   (texto → array de `VmInstr`), crea la VM con `vm.c: vm_create` (que abre o crea la
   base de datos y la migra si es antigua) y la ejecuta con `vm.c: vm_run`.
6. Si `vm_run` falla, `cmd_vm_impl` escribe `error VM lLINEA:cCOLUMNA: mensaje` y sale
   con código 1.

También puedes saltarte el frontend y escribir ensamblador a mano:
`./build/soma_sim vm examples/vm_demo.txt [db]`. Sin `db`, la base de datos es
`:memory:`: existe mientras dura el proceso y se pierde al acabar.

### 1.4 Cómo se ejecuta

```sh
make                                              # compila build/soma_sim
python3 -m src.soma vmrun examples/vm_funciones_demo.soma          # sin base de datos
python3 -m src.soma vmrun examples/vm_dialogo_demo.soma memoria.db # con memoria en disco
./build/soma_sim vm examples/vm_demo.txt          # ensamblador directo
# ver el ensamblador que genera el frontend:
python3 -c "import sys; sys.path.insert(0,'.'); from src.soma.vm_codegen import soma_vm_text; print(soma_vm_text(open('examples/vm_funciones_demo.soma').read()))"
```

---

## 2. Un programa de punta a punta

La mejor forma de entender la VM es seguir un programa pequeño. Este usa una neurona, un
bucle, una función, un texto y la memoria:

```soma
neuron LIF { i_ext: 0pA }
launch { dt 0.1 }

fn doble(x) {
    retorna x * 2
}

total = 0
para i en rango(3) {
    excitar 0 con 100
    pensar 1000
    total = total + spikes(0)
}
si total > 0 {
    imprimir("disparos: " + texto(doble(total)))
} sino {
    imprimir("silencio")
}
recordar "la neurona disparo" saliencia = 0.8
imprimir(recuperar_texto("neurona"))
```

Al ejecutarlo con `python3 -m src.soma vmrun ejemplo.soma` imprime:

```
disparos: 24
la neurona disparo
```

### 2.1 El ensamblador que genera

Esto es exactamente lo que produce `soma_vm_text` para ese programa. He añadido a la
izquierda el **índice** de cada instrucción, empezando en 0: es el número al que apuntan
los saltos (`JUMP 30` significa «sigue en la instrucción 30»). El texto real no lleva ese
índice.

```
 0  PUSH_CONST 0.0
 1  NEW_NEURON
 2  POP
 3  PUSH_CONST 0.0 #@8:1
 4  STORE_GLOBAL "total" #@8:1
 5  PUSH_CONST 0.0 #@9:1
 6  PUSH_CONST 3.0 #@9:1
 7  STORE 1 #@9:1
 8  STORE 0 #@9:1
 9  LOAD 0 #@9:1
10  LOAD 1 #@9:1
11  LT #@9:1
12  JUMP_IF_FALSE 30 #@9:1
13  LOAD 0 #@9:1
14  STORE_GLOBAL "i" #@9:1
15  PUSH_CONST 0.0 #@10:5
16  PUSH_CONST 100.0 #@10:5
17  EXCITE #@10:5
18  PUSH_CONST 1000.0 #@11:5
19  TICK #@11:5
20  LOAD_GLOBAL "total" #@12:13
21  PUSH_CONST 0.0 #@12:21
22  SPIKES #@12:21
23  ADD #@12:19
24  STORE_GLOBAL "total" #@12:5
25  LOAD 0 #@9:1
26  PUSH_CONST 1.0 #@9:1
27  ADD #@9:1
28  STORE 0 #@9:1
29  JUMP 9 #@9:1
30  LOAD_GLOBAL "total" #@14:4
31  PUSH_CONST 0.0 #@14:10
32  GT #@14:10
33  JUMP_IF_FALSE 41 #@14:1
34  PUSH_TEXT "disparos: " #@15:14
35  LOAD_GLOBAL "total" #@15:41
36  CALL 48 #@15:35
37  NATIVE_CALL 8 1 #@15:29
38  ADD #@15:27
39  PRINT #@15:5
40  JUMP 43 #@14:1
41  PUSH_TEXT "silencio" #@17:14
42  PRINT #@17:5
43  PUSH_CONST 0.8 #@19:1
44  MEM_STORE "la neurona disparo" #@19:1
45  MEM_RECALL_TEXT "neurona" #@20:10
46  PRINT #@20:1
47  HALT
48  STORE 0
49  LOAD 0 #@5:13
50  PUSH_CONST 2.0 #@5:15
51  MUL #@5:15
52  RETURN #@5:5
53  PUSH_CONST 0.0
54  RETURN
```

Lo que va detrás de `#@` es la posición en el `.soma` (línea:columna) de la sentencia o
expresión que originó la instrucción. Para la VM es un comentario, pero
`vm_load_text` lo guarda en la instrucción para poder decir dónde falló algo (sección 10).
Si la instrucción viene de un módulo importado (`import aprende`), la anotación lleva
además el fichero, `#@12:5@aprende.soma`: `VmInstr.file` lo guarda y el error sale como
`error VM aprende.soma l12:c5: …`.

### 2.2 Qué hace la VM con cada instrucción

La VM es una **máquina de pila**: casi todas las instrucciones sacan sus operandos de lo
alto de una pila y dejan ahí el resultado. Escribo la pila de izquierda (fondo) a
derecha (tope).

**Construcción de la red (0–2).** `PUSH_CONST 0.0` apila el 0 (la corriente `i_ext` de
la declaración). `NEW_NEURON` lo saca, crea una neurona LIF con parámetros por defecto y
esa corriente, y apila su índice: `[0]`. `POP` lo tira, porque no se usa. Toda
declaración de neurona deja la pila vacía otra vez.

**`total = 0` (3–4).** Apila 0 y `STORE_GLOBAL "total"` lo saca y lo guarda en la
variable global `total`. Pila: `[]`.

**`para i en rango(3)` (5–14 y 25–29).** El bucle necesita dos valores ocultos: el
contador y el final. El compilador los pone en dos **huecos locales** del marco actual
(`STORE 1` guarda el fin, 3; `STORE 0` guarda el contador, 0). En la instrucción 9
empieza cada vuelta: `LOAD 0`, `LOAD 1`, `LT` deja `[1]` si contador < fin y `[0]` si
no. `JUMP_IF_FALSE 30` saca ese valor y, si es falso, salta a la 30 (fuera del bucle).
Si sigue, `LOAD 0` + `STORE_GLOBAL "i"` copia el contador a la variable visible `i`.
Al final de cada vuelta (25–28) suma 1 al contador y `JUMP 9` vuelve a la comprobación.

¿Por qué el contador no es directamente la variable `i`? Porque así reasignar `i` dentro
del bloque no altera las vueltas, como en Python (`vm_codegen.py: _emit_for`).

**Cuerpo del bucle (15–24).** `excitar 0 con 100` apila la neurona (0) y la cantidad
(100); `EXCITE` saca las dos y **suma** 100 pA a la corriente base de la neurona 0.
`pensar 1000` apila 1000 y `TICK` avanza la red 1000 pasos de `dt` = 0.1 ms, es decir,
100 ms de tiempo simulado. `total = total + spikes(0)` apila `total`, apila 0, `SPIKES`
cambia el 0 por el número de spikes acumulados por la neurona 0, `ADD` suma y
`STORE_GLOBAL` guarda.

Con 100 pA la neurona no llega al umbral (sección 8.1 explica la cuenta), con 200 pA
dispara 3 veces en esos 100 ms y con 300 pA lleva 9 acumulados. Así que `total` acaba
valiendo 0 + 3 + 9 = 12.

**`si total > 0 { ... } sino { ... }` (30–42).** Compara, y `JUMP_IF_FALSE 41` salta a
la rama `sino` si es falso. Si es cierto, ejecuta la rama `si` y al final `JUMP 43`
salta por encima de la rama `sino`.

**La llamada `doble(total)` (35–37 y 48–54).** Pila antes de llamar:
`["disparos: ", 12]`. `CALL 48` guarda en la **pila de llamadas** (distinta de la de
valores) que al volver hay que seguir en la 37, sube un nivel de profundidad y salta a la
48. Las funciones se emiten detrás del `HALT`, así que el programa principal nunca entra
en ellas por accidente. `STORE 0` saca el argumento 12 y lo guarda en el hueco local 0
**del nuevo marco** (la profundidad 1 tiene sus propios 32 huecos). `LOAD 0`,
`PUSH_CONST 2.0`, `MUL` dejan `["disparos: ", 24]` y `RETURN` vuelve a la 37. Las
instrucciones 53–54 (`PUSH_CONST 0.0`, `RETURN`) son el «retorna 0» que el compilador
añade al final de toda función por si no tiene `retorna`: así **toda llamada deja
exactamente un valor**.

**`texto(...)` y la suma de textos (37–39).** `NATIVE_CALL 8 1` llama a la función
nativa número 8 (`texto`) con 1 argumento: saca 24 y apila el texto `"24"`. `ADD` ve dos
textos y los concatena: `"disparos: 24"`. `PRINT` lo imprime.

**Memoria (43–46).** `PUSH_CONST 0.8` apila la saliencia (importancia) y
`MEM_STORE "la neurona disparo"` inserta un **engrama** (un recuerdo) en la tabla
`engrams` de SQLite con ese texto y esa saliencia. `MEM_RECALL_TEXT "neurona"` busca el
engrama más reciente que contenga «neurona» y apila su contenido como texto. `PRINT` lo
imprime.

**`HALT` (47).** Termina con éxito.

### 2.3 Qué enseña este ejemplo

- Las variables de nivel superior son **globales con nombre** (`STORE_GLOBAL "total"`,
  incluida `i`). Las de dentro de una `fn` son **huecos locales numerados** (`STORE 0`).
- Los saltos usan **índices absolutos** de instrucción. Por eso el compilador no puede
  insertar nada delante de un salto ya emitido sin desplazar todos los destinos.
- Cada sentencia deja la pila **como estaba**. Si una sentencia dejara un valor de más,
  un bucle de 300 vueltas llenaría la pila (256 huecos) y fallaría.
- Las funciones van después del `HALT`, se enlazan al final y siempre devuelven un valor.
- Neurona, tiempo y memoria son instrucciones como las demás.

---

## 3. El ensamblador de texto

La VM no ejecuta el texto directamente: primero `vm.c: vm_load_text` lo convierte en un
array de `VmInstr` (definido en `vm.h`):

```c
typedef struct {
    int op;           /* VmOpcode */
    double num;       /* operando numérico */
    const char *text; /* operando de texto, o NULL */
    int line;         /* posición en el .soma; 0 = desconocida */
    int column;
} VmInstr;
```

### 3.1 Formato

- Una instrucción por línea: `OP`, `OP numero` u `OP "texto"`.
- `#` empieza un comentario, salvo dentro de comillas.
- Un comentario de la forma `#@LINEA:COLUMNA` justo tras la instrucción no se descarta:
  se guarda en `line` y `column`.
- Las líneas vacías o solo con comentario **no cuentan** como instrucción. El índice de
  una instrucción es su posición entre las instrucciones reales, no el número de línea
  del fichero. Tenlo en cuenta al escribir saltos a mano.
- El nombre del opcode se busca en la tabla `VM_OPS` al final de `vm.c`, comparando el
  nombre completo (seguido de espacio o fin de línea).

### 3.2 Textos y escapes

Solo `PUSH_TEXT` admite escapes (`\n`, `\t`, `\r`, `\"`, `\\`); `vm.c: vm_unescape` los
interpreta y exige que no haya nada tras la comilla de cierre. En los demás opcodes con
texto (`MEM_STORE "..."`, `LOAD_GLOBAL "..."`, `SNAPSHOT_SAVE "..."`...) la barra es
literal y el texto termina en la **primera** comilla. Por eso el compilador, si un texto
constante contiene comillas o saltos de línea, no lo pone en la instrucción: lo apila con
`PUSH_TEXT` y usa la variante del opcode que toma el texto de la pila
(`vm_codegen.py: _emit_text_op`).

Los opcodes de memoria que buscan o guardan texto (`MEM_STORE`, `MEM_RECALL`,
`MEM_RECALL_TEXT`, `MEM_RECALL_SIMILAR`, `MEM_LIST`, `MEM_RECALL_HYBRID`) tienen esas dos
formas: con el texto entre comillas, o sin él, y entonces lo sacan del tope de la pila
(`vm.c: vm_takes_stack_text`).

### 3.3 Operandos

| Opcode | Operando |
|---|---|
| `PUSH_CONST`, `JUMP`, `JUMP_IF_FALSE`, `CALL`, `LOOP`, `LOAD`, `STORE`, `BUILD_VECTOR`, `BUILD_DICT`, `TRACE` | número obligatorio |
| `PUSH_TEXT` | texto obligatorio, con escapes |
| `MEM_STORE "t" [tipo]` | texto y, opcional, código de tipo 0..5 |
| `MEM_LIST "t" k`, `MEM_RECALL_HYBRID "t" k` | texto y límite |
| `MEM_REPLAY [k]` | tamaño de muestra opcional |
| `NATIVE_CALL idx argc` | dos enteros; se guardan empaquetados como `idx*10000 + argc` en `num` |
| `MEM_RECALL`, `MEM_RECALL_TEXT`, `MEM_RECALL_SIMILAR`, `SNAPSHOT_SAVE`, `SNAPSHOT_LOAD`, `SESSION_OPEN`, `RUN_SCRIPT`, `STORE_GLOBAL`, `LOAD_GLOBAL` | texto entre comillas |
| el resto | ninguno |

### 3.4 Por qué texto y no bytecode binario

El programa que llega a la VM es texto legible. Esto tiene varias ventajas que se usan en
el proyecto:

- Se puede escribir y depurar a mano (`examples/vm_*.txt`), y ver lo que genera el
  compilador con una línea de Python.
- Los **scripts** guardados en la base de datos se guardan como fuente (la columna
  `bytecode` de `script_versions` está siempre vacía). Como el número de cada opcode no se
  guarda en ningún sitio, reordenar el `enum` de `vm.h` no rompe datos guardados.
- Las marcas `#@l:c` viajan con el texto sin un formato aparte.

El precio es que ensamblar es una pasada de texto cada vez que se ejecuta, y que el
mensaje de error del ensamblador es pobre: `vm_load_text` devuelve -1 sin decir qué línea
falló (`error: no se pudo ensamblar 'FICHERO'`).

---

## 4. El modelo de valores

### 4.1 Todo es un `double`

Cada hueco de la pila, cada variable local y cada global es un `double` de C (64 bits).
Los números se guardan tal cual. Pero un programa también maneja textos, listas y
diccionarios. ¿Cómo caben en un `double`?

La respuesta es una técnica llamada **NaN-boxing** (NaN etiquetado). En el formato
IEEE 754 de los `double`, cuando los 11 bits del exponente están todos a 1 y la mantisa no
es cero, el valor es un NaN («not a number»). Hay muchísimos patrones de bits distintos
que son NaN, y la aritmética normal solo produce uno o dos de ellos. Así que se reservan
dos familias de NaN como **etiquetas**:

```
 bits 63..48 (16 bits)   bits 47..32   bits 31..0
+----------------------+-------------+----------------------------+
| 0x7FFC  = texto      |     0       | índice en vm->texts        |
| 0x7FFD  = colección  |     0       | índice en vm->colls        |
+----------------------+-------------+----------------------------+
```

`vm.c: vm_tagged` construye ese patrón; `vm_tag` lee los 16 bits altos; `vm_is_text` y
`vm_is_collection` comprueban la etiqueta; `vm_text_of` y `vm_collection_of` devuelven el
objeto real (o `NULL` si el índice no apunta a nada vivo).

**Por qué así.** La VM nació manejando solo números con una pila de `double`. Cuando
llegaron los textos (ola «textos como valores») y las colecciones, esta técnica permitió
añadirlos sin cambiar ni la pila, ni los locales, ni las globales, ni la forma de las
instrucciones. Copiar un valor es copiar 8 bytes.

**Por qué no se pueden falsificar.** Un programa podría intentar fabricar un NaN con la
etiqueta de texto (por ejemplo, `strtod` acepta `"nan(...)"`). Para evitarlo,
`vm.c: vm_push` convierte en un NaN normal cualquier valor que llegue con una de esas
etiquetas. Solo las funciones que crean textos y colecciones usan `vm_push_value`, que
no normaliza. Regla práctica:

| Función | Uso |
|---|---|
| `vm_push(vm, x)` | apilar un **número** calculado (normaliza NaN ajenos) |
| `vm_push_value(vm, v)` | apilar un valor que ya es un texto o colección válido |
| `vm_pop(vm, &x)` | sacar un **número**; si es texto o colección, falla con un mensaje claro |
| `vm_pop_value(vm, &v)` | sacar cualquier valor |
| `vm_pop_text(vm, &s, &len)` | sacar un texto; falla si no lo es |
| `vm_pop_truth(vm, &b)` | sacar cualquier valor y decir si es verdadero |

Si una instrucción nueva solo trabaja con números, usa `vm_pop`/`vm_push` y los errores
de tipo saldrán solos.

### 4.2 Dónde viven los valores

```mermaid
flowchart TB
    subgraph Vm["struct Vm"]
      S["stack[256]<br/>pila de valores, sp"]
      L["locals[65 x 32]<br/>huecos locales por marco"]
      G["global_names[128] / global_values[128]"]
      C["call_stack[64]<br/>direcciones de vuelta"]
      T["texts[] (VmText)<br/>tabla de textos con huecos libres"]
      K["colls[] (VmCollection*)<br/>tabla de listas y diccionarios"]
    end
    S -- "NaN 0x7FFC + índice" --> T
    S -- "NaN 0x7FFD + índice" --> K
    L --> T
    L --> K
    G --> T
    G --> K
    K -- "elementos y claves" --> T
    K -- "colecciones anidadas" --> K
```

- **Pila de valores** (`vm->stack`, `vm->sp`): 256 huecos (`VM_STACK_MAX`). Llenarla da
  `pila llena`; sacar de una vacía, `stack underflow`.
- **Locales**: un único array `vm->locals` de `(64 + 1) × 32` huecos. El marco de
  profundidad `d` usa los huecos `d*32 .. d*32+31`. `LOAD s` y `STORE s` acceden al hueco
  `call_depth * 32 + s`. El «+1» es para el marco principal (profundidad 0), que también
  tiene locales: los usan los contadores de `para`. Faltaba ese +1 y la VM escribía fuera
  del array a profundidad 64; se arregló en la ola de funciones.
- **Los locales no se limpian** entre llamadas: una función que lee un hueco antes de
  escribirlo vería lo que dejó la llamada anterior a esa profundidad. Por eso el
  **parser** comprueba que toda local tenga valor antes de usarse
  (`la variable local x puede no tener valor aqui`).
- **Globales**: hasta 128 (`VM_MAX_GLOBALS`), buscadas por nombre con un recorrido lineal
  (`vm.c: vm_find_global`). Leer una que no existe da `variable no definida`.
- **Pila de llamadas** (`vm->call_stack`): hasta 64 niveles (`VM_CALL_MAX_DEPTH`); solo
  guarda la dirección de vuelta.

### 4.3 Textos y colecciones

Un texto (`VmText`) es un `char *` terminado en `\0` con su longitud en bytes, en UTF-8.
Una colección (`VmCollection`) es una lista o un diccionario:

- **Lista**: `vals[0..len-1]`.
- **Diccionario**: `keys[i] → vals[i]`, **en orden de inserción**. Si tiene más de 8
  claves se construye además un índice hash (`slots`, direccionamiento abierto, con al
  menos el doble de huecos que claves) para buscar rápido (`vm.c: vm_dict_find`,
  `vm_dict_set`, `vm_dict_reindex`). Las claves pueden ser números o textos; dos textos
  son la misma clave si tienen los mismos bytes.

Las dos tablas (`vm->texts` y `vm->colls`) reutilizan huecos: al liberar un elemento, su
índice entra en una lista de huecos libres (`free_text`, `free_coll`) y lo usará el
siguiente que se cree.

**Semántica de referencias, como en Python.** Copiar un valor colección copia el índice,
no la colección. Una función que recibe una lista puede modificarla y el llamante lo
verá. Lo que no puede hacer una función es reasignar una global (sección 7.6).

### 4.4 El recolector de basura

Los textos y colecciones que ya no se usan se liberan solos con un recolector de tipo
**marcar y barrer** (`vm.c: vm_collect`):

1. **Marcar.** Parte de las «raíces»: la pila (hasta `sp`), **todos** los huecos
   locales (también los de marcos ya cerrados) y las globales. Todo texto o colección
   alcanzable se marca. Las colecciones marcadas se meten en una lista `pending` para
   recorrer sus elementos (y claves) después; así no hay recursión, y una lista que se
   contiene a sí misma (un ciclo) no cuelga al recolector.
2. **Barrer.** Recorre las dos tablas; lo no marcado se libera y su hueco pasa a la
   lista de libres. Lo marcado se desmarca para la próxima vez.

**Cuándo se ejecuta.** Al principio de cada instrucción, `vm_run` mira si
`vm->heap_bytes` (memoria viva estimada de textos y colecciones) pasa de
`vm->heap_gc_at`. Tras recolectar, el siguiente umbral es el doble de lo que queda vivo,
entre 1 MiB y 64 MiB. Si tras recolectar sigue habiendo más de 64 MiB vivos, la ejecución
falla con `memoria de textos y listas agotada (64 MiB)`.

**Por qué solo entre instrucciones.** Mientras una instrucción se ejecuta puede tener
valores que ya sacó de la pila y todavía no ha apilado de vuelta (por ejemplo, `ADD` de
dos textos saca los dos y luego crea el nuevo). Si el recolector actuara en medio, los
liberaría. Entre instrucciones, todo valor vivo está en una raíz. Por la misma razón:
**un puntero a texto obtenido con `vm_pop_text` vale solo hasta la siguiente
instrucción**.

**Por qué marca también los locales muertos.** Es más sencillo y seguro: puede retener
algo más de memoria de la necesaria, pero nunca deja un valor apuntando a un hueco que
ya se ha reciclado para otra cosa.

El recolector se comprobó con programas aleatorios comparados contra Python (14 853
resultados iguales) forzando una recolección en cada instrucción (CLAUDE.md, ola de
listas).

### 4.5 Verdad, igualdad y orden

- **Verdad** (`vm.c: vm_pop_truth`): 0, el texto vacío y la colección vacía son falsos;
  todo lo demás, verdadero. La usan `JUMP_IF_FALSE`, `AND`, `OR` y `NOT`.
- **Igualdad** (`EQ`, `NE`, `vm.c: vm_compare` y `vm_equal`): valores de distinto tipo
  nunca son iguales (`"5" == 5` es falso). Los textos se comparan por bytes. Las
  colecciones se comparan por contenido, recursivamente (en los diccionarios da igual el
  orden), con un límite de anidamiento de 100 (`VM_MAX_NESTING`) y un presupuesto de
  50 millones de comparaciones para no colgarse.
- **Orden** (`LT`, `LE`, `GT`, `GE`): solo entre dos números o dos textos (con `strcmp`,
  byte a byte: las mayúsculas van antes que las minúsculas y las letras con tilde al
  final). Ordenar un texto con un número, o una colección, es un error.

### 4.6 Límites

| Límite | Valor | Constante |
|---|---|---|
| Pila de valores | 256 | `VM_STACK_MAX` |
| Profundidad de llamadas | 64 | `VM_CALL_MAX_DEPTH` |
| Huecos locales por marco | 32 | `VM_LOCALS_PER_FRAME` |
| Globales | 128 | `VM_MAX_GLOBALS` |
| Un texto | 1 MiB | `VM_MAX_TEXT_LEN` |
| Textos y colecciones vivos | 64 MiB | `VM_MAX_HEAP_BYTES` |
| Anidamiento al comparar o escribir colecciones | 100 | `VM_MAX_NESTING` |
| Neuronas | 100 000 | `VM_MAX_NEURONS` |
| Sinapsis | 1 000 000 | `VM_MAX_SYNAPSES` |
| `para` anidados en un marco | 16 (2 huecos cada uno) | `_VM_LOCALS` en `vm_codegen.py` |
| Elementos de un literal que pasan por la pila | 16 | `_LITERAL_ON_STACK` en `vm_codegen.py` |

El último merece explicación: un literal `[1, 2, ..., 1000]` no puede apilar 1000
valores en una pila de 256. El compilador apila los 16 primeros, crea la lista con
`BUILD_VECTOR 16` y añade el resto uno a uno con la nativa `agregar`
(`vm_codegen.py: _emit_list`, `_emit_dict`).

---

## 5. El intérprete: `vm_run`

`vm.c: vm_run(vm, code, len)` es el corazón de la VM. Su estructura es la de cualquier
intérprete:

```c
size_t pc = 0;                         /* contador de programa */
while (pc < len) {
    const VmInstr *in = &code[pc];
    vm->error_line = in->line;         /* por si esta instrucción falla */
    vm->error_column = in->column;
    if (vm->heap_bytes > vm->heap_gc_at) { vm_collect(vm); ... }
    if (vm->trace_enabled) fprintf(stderr, "[trace] pc=... op=... sp=... depth=...\n");
    switch (in->op) {
    case VM_HALT: return 0;
    case VM_PUSH_CONST: if (vm_push(vm, in->num) != 0) return -1; break;
    ...
    case VM_JUMP: ...; pc = target; continue;   /* no incrementa pc */
    ...
    default: return vm_fail(vm, "opcode desconocido");
    }
    pc++;
}
return 0;                              /* llegar al final también es éxito */
```

Detalles que conviene conocer:

- **`break` frente a `continue`.** Tras un `case` normal, `break` sale del `switch` y el
  `pc++` del final pasa a la siguiente instrucción. Las instrucciones que cambian el
  `pc` (`JUMP`, `JUMP_IF_FALSE` cuando salta, `CALL`, `RETURN`, `LOOP` cuando repite)
  usan `continue` para no incrementarlo.
- **Errores.** Cualquier fallo hace `return vm_fail(vm, "mensaje")` (o `return -1` si una
  función interna ya llamó a `vm_fail`). `vm_fail` copia el mensaje en `vm->error` (128
  bytes) y devuelve -1. La posición queda en `error_line`/`error_column`. No hay
  excepciones ni recuperación: el programa termina.
- **El estado sobrevive a `vm_run`.** La pila, las neuronas, las globales... siguen en
  la `Vm` después de volver. Los tests aprovechan esto: llaman varias veces a `vm_run`
  con trozos distintos sobre la misma VM y miran el tope con `vm_stack_top`.
- **Un solo hilo.** No hay concurrencia dentro de la VM. Dos procesos pueden usar la
  misma base de datos; de eso se encargan las sesiones (sección 9.9).
- **`TRACE 1`** activa un volcado por `stderr` de cada instrucción (`pc`, número de
  opcode, altura de pila y profundidad de llamadas). El número de opcode es su posición
  en el `enum` de `vm.h` (0 = `HALT`, 1 = `PUSH_CONST`, ..., 13 = `PRINT`).

---

## 6. El juego de instrucciones completo

Hay 88 opcodes (el `enum VmOpcode` de `vm.h` y la tabla `VM_OPS` de `vm.c` tienen los
mismos 88). La referencia comentada está en la cabecera de `vm.h`; aquí van agrupados,
con su efecto sobre la pila.

**Notación.** `a b → r` quiere decir: antes, la pila termina en `a` y encima `b` (el
tope); la instrucción los saca y deja `r`. `→` solo, sin nada a la derecha, quiere decir
que no deja nada. Salvo que se diga otra cosa, los operandos son números y un texto o
colección en su lugar da error de tipo.

### 6.1 Pila y aritmética

| Opcode | Pila | Efecto |
|---|---|---|
| `PUSH_CONST x` | `→ x` | apila un número |
| `PUSH_TEXT "t"` | `→ t` | crea un texto y lo apila (admite escapes) |
| `POP` | `v →` | descarta el tope (cualquier tipo) |
| `DUP` | `v → v v` | duplica el tope (cualquier tipo; copia la referencia) |
| `SWAP` | `a b → b a` | intercambia |
| `ADD` | `a b → a+b` | números: suma. Dos textos: concatenación nueva. Dos listas: lista nueva con las dos. Texto con número: error («convierte con texto(n)») |
| `SUB`, `MUL` | `a b → r` | resta, producto |
| `DIV` | `a b → a/b` | división; `b == 0` es error |
| `MOD` | `a b → fmod(a,b)` | resto; `b == 0` es error |
| `POW` | `a b → a^b` | potencia (`pow` de C) |
| `NEG` | `a → -a` | cambio de signo |

### 6.2 Comparación y lógica

| Opcode | Pila | Efecto |
|---|---|---|
| `EQ`, `NE` | `a b → 1/0` | igualdad por contenido, cualquier tipo (sección 4.5) |
| `LT`, `LE`, `GT`, `GE` | `a b → 1/0` | orden entre dos números o dos textos |
| `AND`, `OR` | `a b → 1/0` | lógica sobre la verdad de ambos (los dos ya evaluados) |
| `NOT` | `a → 1/0` | negación de la verdad |

`AND` y `OR` evalúan los dos lados porque ya están en la pila. El compilador **no los
usa** para `y`/`o`: emite saltos para que el lado derecho no se evalúe si el izquierdo
decide (cortocircuito), y así `i < n y spikes(i) > 0` no falla con `i` fuera de rango
(`vm_codegen.py: _emit_expr_code`, caso `"y"`/`"o"`).

### 6.3 Control de flujo

| Opcode | Pila | Efecto |
|---|---|---|
| `JUMP k` | | `pc = k` |
| `JUMP_IF_FALSE k` | `v →` | si `v` es falso, `pc = k` |
| `CALL k` | | guarda `pc+1` en la pila de llamadas, sube la profundidad y salta a `k` (máx. 64) |
| `RETURN` | | baja la profundidad y vuelve a la dirección guardada; sin `CALL` previo, error |
| `LOOP k` | `n → n-1` o `n →` | resta 1 al contador del tope; si queda > 0 salta a `k` dejándolo en la pila; si llega a 0 lo saca y sigue. El cuerpo se ejecuta al menos una vez |
| `HALT` | | termina con éxito |
| `BREAK` | | termina con éxito (igual que `HALT`) |

Los destinos son índices absolutos y deben estar dentro del programa (`k < len`). `CALL`
y `LOOP` exigen además que `k` sea entero. `LOOP` lo emite solo el ensamblador manual; el
compilador usa `JUMP`/`JUMP_IF_FALSE`.

Ejemplo de `LOOP` (imprime 3, 2, 1):

```
PUSH_CONST 3     # 0
DUP              # 1  <- destino del LOOP
PRINT            # 2
LOOP 1           # 3
HALT             # 4
```

### 6.4 Locales, globales y colecciones

| Opcode | Pila | Efecto |
|---|---|---|
| `LOAD s` | `→ v` | apila el hueco local `s` (0..31) del marco actual |
| `STORE s` | `v →` | guarda en el hueco local `s` |
| `LOAD_GLOBAL "n"` | `→ v` | apila la global `n`; si no existe, `variable no definida` |
| `STORE_GLOBAL "n"` | `v →` | crea o cambia la global `n` |
| `BUILD_VECTOR n` | `v1 .. vn → lista` | lista nueva con los `n` valores, en orden |
| `BUILD_DICT p` | `k1 v1 .. kp vp → dic` | diccionario con `p` pares; clave repetida: gana la última |
| `INDEX` | `c i → elemento` | lista: índice entero (negativo cuenta desde el final). Diccionario: clave (si falta, error). Texto: el carácter `i` (UTF-8) como texto |
| `SET_INDEX` | `c i v → 1` | cambia un elemento. En una lista admite `i == longitud` (añade al final). Un texto no se puede modificar |
| `COLLECTION_LEN` | `c → n` | número de elementos |

### 6.5 Neuronas y tiempo

| Opcode | Pila | Efecto |
|---|---|---|
| `NEW_NEURON` | `i_ext → idx` | LIF por defecto (τ 20 ms, reposo -70 mV, umbral -55 mV, reset -75 mV, R 100 MΩ) |
| `NEW_NEURON_PARAMS` | `i_ext tau_m v_rest v_thresh v_reset r_m → idx` | LIF con parámetros |
| `NEW_NEURON_IZH` | `v0 a b c d i_ext → idx` | Izhikevich |
| `NEW_NEURON_ADEX` | `i_ext tau_m v_rest v_thresh v_reset r_m delta_t tau_w a b → idx` | AdEx |
| `NEW_NEURON_HH` | `i_ext → idx` | Hodgkin-Huxley (corriente en µA/cm²) |
| `NEW_NEURON_MULTI2` | `i_soma i_dend tau_m v_rest v_thresh v_reset r_m tau_d v_rest_d r_d g_c → idx` | bicompartimental (soma + dendrita) |
| `EXCITE` | `idx cantidad →` | **suma** `cantidad` a la corriente base de la neurona |
| `ACT` | `idx valor → 1` | **fija** la corriente base |
| `SET_PARAM` | `idx param valor → 1` | cambia un parámetro: 0 `i_ext`, 1 `v_thresh`, 2 `tau_m`, 3 `i_dend` (si el modelo no lo tiene, error) |
| `TICK` | `n →` | avanza la red `n` pasos de `dt` (`vm.c: vm_do_tick`) |
| `RECORD_TICK` | `pasos idx →` | como `TICK`, pero imprime `time_ms,v_mv` y una fila por paso con el voltaje de `idx` |
| `SPIKES` | `idx → n` | spikes acumulados por esa neurona desde que se creó (`cargar` restaura el conteo guardado) |
| `VOLTAGE` | `idx → v` | voltaje actual (en Multi2, el del soma) |
| `READ_LAYER` | `idx → n` | cuántas neuronas hay del mismo modelo que `idx` |
| `SET_DT` | `dt →` | paso de integración en ms (por defecto 0.1). Debe ir **antes** de crear sinapsis, porque sus factores de decaimiento se calculan al crearlas |

### 6.6 Sinapsis y dinámica

| Opcode | Pila | Efecto |
|---|---|---|
| `NEW_SYNAPSE` | `pre post nS retardo →` | química AMPA (subida 0.5 ms, bajada 5 ms, inversión 0 mV) |
| `NEW_SYNAPSE_TAUS` | `pre post nS retardo subida bajada →` | química con constantes de tiempo propias (exige `bajada > subida > 0`) |
| `NEW_SYNAPSE_TAUS_REV` | `pre post nS retardo subida bajada inversión →` | lo mismo con potencial de inversión (inhibidora si es negativo, p. ej. -80) |
| `NEW_SYNAPSE_NMDA_REV` | `pre post nS retardo subida bajada inversión →` | química con bloqueo por magnesio dependiente del voltaje |
| `NEW_SYNAPSE_BASIC` | `pre post nS retardo →` | básica: un pulso de un paso al vencer el retardo, sin plasticidad |
| `NEW_SYNAPSE_BASIC_REV` | `pre post nS retardo inversión →` | básica con inversión |
| `NEW_SYNAPSE_GAP` | `pre post nS →` | eléctrica (gap junction): instantánea y en los dos sentidos |
| `SET_DOPAMINE` | `d →` | factor que multiplica el STDP pairwise (por defecto 1) |
| `SET_PLASTICITY` | `modo →` | 0 pairwise, 1 triplet, 2 BCM, 3 por recompensa |
| `SET_HOMEOSTASIS` | `objetivo_hz eta tau_ms →` | homeostasis del umbral en neuronas LIF (objetivo 0 la apaga) |
| `SET_PRUNING` | `periodo_pasos umbral_w →` | cada `periodo` pasos desconecta las químicas con peso ≤ umbral (periodo 0 la apaga) |

Estos opcodes no apilan el número de la sinapsis creada. La nativa `conectar` sí lo
devuelve (sección 6.10).

### 6.7 Memoria (engramas en SQLite)

| Opcode | Pila | Efecto |
|---|---|---|
| `MEM_STORE "t" [tipo]` | `saliencia →` | guarda un engrama con texto `t`, esa saliencia y tipo (0 episódica, 1 semántica, 2 procedimental, 3 asociativa, 4 identidad, 5 emocional) |
| `MEM_STORE [tipo]` | `saliencia t →` | igual, con el texto en el tope |
| `MEM_RECALL "t"` | `→ saliencia` | saliencia del engrama más reciente que contiene `t`, o -1 |
| `MEM_RECALL_TEXT "t"` | `→ texto` | contenido de ese mismo engrama, o `""` |
| `MEM_RECALL_SIMILAR "t"` | `→ texto` | contenido del engrama más relacionado por palabras (léxico), o `""` |
| `MEM_LIST "t" k` | `→ n` | imprime hasta `k` saliencias de engramas que contienen `t`, del más reciente al más antiguo |
| `MEM_RECALL_HYBRID "t" k` | `→ n` | imprime las `k` mejores puntuaciones híbridas `0.7·(cos+1)/2 + 0.3·contiene` |
| `MEM_FORGET` | `umbral → n` | borra los engramas con saliencia < umbral |
| `MEM_FORGET_ID` | `id → 0/1` | borra un engrama por id |
| `MEM_CONSOLIDATE` | `→ n` | borra duplicados exactos (deja el más reciente de cada texto) |
| `MEM_REPLAY [k]` | `→ n` | refuerza una muestra de engramas recuperados antes (sección 9.7) |
| `MEM_LINK` | `id1 id2 peso → 1` | inserta un enlace en `engram_links` |

Las variantes sin texto entre comillas toman el texto del tope (sección 3.2).

### 6.8 Persistencia, sesiones, transacciones y scripts

| Opcode | Pila | Efecto |
|---|---|---|
| `SNAPSHOT_SAVE "b"` | | guarda la red (neuronas y sinapsis) con el nombre `b`, sustituyendo la anterior |
| `SNAPSHOT_LOAD "b"` | | sustituye la red por la guardada; error si no existe |
| `SESSION_OPEN "b"` | | abre una sesión sobre el cuerpo `b`; error si ya hay una abierta en la BD |
| `SESSION_CLOSE` | | la cierra (hace rollback si hay transacción abierta) |
| `TX_BEGIN` | | `BEGIN` de SQLite; no se anidan |
| `TX_COMMIT` | | con sesión abierta, sube la versión del cuerpo solo si nadie la cambió (si no, rollback y error); luego `COMMIT` |
| `TX_ROLLBACK` | | `ROLLBACK` |
| `RUN_SCRIPT "n"` | `→ rc` | ejecuta el script guardado `n` en un proceso hijo aislado, imprime su salida y apila 0 (bien), 1 (tiempo agotado) o -1 (error) |

### 6.9 Entrada, salida y depuración

| Opcode | Pila | Efecto |
|---|---|---|
| `PRINT` | `v →` | imprime un número (`%g`), un texto o una colección (escrita como literal) y un salto de línea |
| `INPUT` | `→ x` | lee una línea de la entrada estándar y la convierte en número; EOF o algo que no empiece por número es error |
| `INPUT_TEXT` | `→ t` | lee una línea como texto (sin el salto ni un `\r` final); EOF es error |
| `INPUT_READY` | `→ 1/0` | 1 si queda entrada; espera (bloquea) hasta saberlo |
| `TRACE 0/1` | | apaga o enciende el volcado de traza |

Antes de leer, la VM vacía `stdout` (`fflush`), para que la pregunta se vea aunque la
salida vaya a un tubo (`vm.c: vm_read_line`).

### 6.10 `NATIVE_CALL`: las funciones internas

`NATIVE_CALL idx argc` saca `argc` argumentos (el último está en el tope) y apila el
resultado de la función número `idx`. `vm_run` reparte por rangos de `idx` a funciones
auxiliares; el número de argumentos se comprueba dos veces: el parser al compilar
(`parser.py: FUNCTIONS`) y la VM al ejecutar.

| idx | Nombre en `.soma` | Args | Qué hace | Implementación |
|---|---|---|---|---|
| 0–7 | `sin` `cos` `sqrt` `exp` `log` `abs` `min` `max` | 1,1,1,1,1,1,2,2 | matemáticas; `sqrt` de negativo y `log` de no positivo son error | `switch` en `vm_run` |
| 8 | `texto(x)` | 1 | número → texto (como `PRINT`); colección → su representación | `vm_native_text` |
| 9 | `numero(t)` | 1 | texto → número (decimal completo, admite espacios alrededor); un número se devuelve igual | `vm_native_text` |
| 10 | `es_numero(t)` | 1 | 1 si `numero(t)` funcionaría | `vm_native_text` |
| 11 | `longitud(x)` | 1 | caracteres de un texto (no bytes), o elementos de una colección | `vm_native_text` |
| 12 | `contiene(donde, que)` | 2 | texto dentro de texto; elemento de una lista; clave de un diccionario | `vm_native_text` / `vm_contains` |
| 13 | `minusculas(t)` | 1 | minúsculas en ASCII y letras latinas hasta U+00DE | `vm_native_text` |
| 14 | `agregar(l, x)` | 2 | añade al final y devuelve la misma lista | `vm_native_collection` |
| 15 | `quitar(c, i)` | 2 | saca y devuelve el elemento `i` de una lista o la clave `i` de un diccionario | `vm_native_collection` |
| 16 | `claves(d)` | 1 | lista nueva con las claves | `vm_native_collection` |
| 17 | `ordenar(l)` | 1 | lista nueva ordenada (solo números o solo textos) | `vm_native_collection` |
| 18 | `unir(l, sep)` | 2 | texto con los elementos unidos por `sep` | `vm_native_collection` |
| 19 | `dividir(t [, sep])` | 1–2 | lista de trozos; sin `sep`, por espacios en blanco | `vm_native_collection` |
| 20 | `trozo(x, ini [, fin])` | 2–3 | sublista o subtexto; índices negativos desde el final, recortados | `vm_native_collection` |
| 21 | `copiar(c)` | 1 | copia superficial | `vm_native_collection` |
| 22 | `obtener(d, k, si_falta)` | 3 | valor de la clave o `si_falta` | `vm_native_collection` |
| 23 | (interna) | 1 | lo que recorre `para x en c`: la lista misma, las claves de un diccionario o los caracteres de un texto | `vm_native_collection` |
| 24 | `azar()` | 0 | uniforme en [0, 1) con el generador del programa | `vm_native_network` |
| 25 | `semilla(n)` | 1 | reinicia ese generador (misma semilla, misma serie) | `vm_native_network` |
| 26 | `conectar(pre, post, nS [, retardo])` | 3–4 | crea una sinapsis química y devuelve su número; `nS` < 0 la hace inhibidora | `vm_native_network` / `vm_connect` |
| 27 | `conexion(pre, post)` | 2 | número de la sinapsis viva entre ellas, o -1 | `vm_native_network` |
| 28 | `peso(c)` | 1 | peso `w` (0..1) | `vm_native_network` |
| 29 | `fijar_peso(c, w)` | 2 | fija el peso | `vm_native_network` |
| 30 | `aprender_con_recompensa(tau_ms)` | 1 | activa el modo 3 y fija la duración de la traza | `vm_native_network` |
| 31 | `recompensar(r)` | 1 | aplica `r ×` traza a los pesos; devuelve el cambio total | `vm_native_network` / `vm_reward` |
| 32 | `neuronas()` | 0 | cuántas hay | `vm_native_growth` |
| 33 | `conexiones()` | 0 | lista de `[pre, post, peso]` de las químicas vivas | `vm_native_growth` |
| 34 | `crear_neurona([modelo])` | 0–1 | neurona nueva (copia del modelo de otra, o LIF por defecto) | `vm_native_growth` / `vm_create_neuron` |
| 35 | `desconectar(c)` | 1 | elimina una sinapsis química | `vm_native_growth` / `vm_disconnect` |
| 36 | `podar(minimo)` | 1 | elimina las químicas con peso < mínimo; devuelve cuántas | `vm_native_growth` |
| 37 | `brotar(desde, hacia, n, nS)` | 4 | crea hasta `n` conexiones entre neuronas que se activaron juntas | `vm_native_growth` / `vm_sprout` |
| 38 | `plasticidad(c)` | 1 | 1 − rigidez de la sinapsis | `vm_native_stable` |
| 39 | `fijar_plasticidad(c, f)` | 2 | fija la plasticidad (0..1) | `vm_native_stable` |
| 40 | `calibrar(neurona)` | 1 | ajusta sus entradas para que responda solo a todas juntas | `vm_native_stable` / `vm_calibrate` |
| 41 | `aprender_caso(casos, entradas, salidas, r [, nS])` | 4–5 | aprende un caso y crece si hace falta | `vm_native_stable` / `vm_learn_case` |
| 42 | `parecido(a, b)` | 2 | relación entre palabras según el léxico, de 0 a 1 | `vm_native_similar` |

Las funciones que no son nativas aunque lo parezcan (`spikes`, `voltaje`, `leer_entrada`,
`leer_texto`, `hay_entrada`, `recuperar`, `recuperar_texto`, `recuperar_similar`) se
compilan a su opcode propio (`SPIKES`, `VOLTAGE`, `INPUT`, `INPUT_TEXT`, `INPUT_READY`,
`MEM_RECALL`...).

---

## 7. Cómo un `.soma` se convierte en ensamblador

Todo esto vive en `src/soma/vm_codegen.py`. La función de entrada es `soma_vm_text`.

### 7.1 Lo que hace el parser antes

`parser.py: parse_soma` produce un `Program` con `neurons`, `synapses`, `networks`,
`launch`, `functions` y `body`. Para la VM importa saber:

- Las expresiones del cuerpo son objetos `Expr` (ver `ast_nodes.py`) con un campo `op`:
  `"texto"`, `"var"` (global), `"local"` (con `slot`), `"lista"`, `"diccionario"`,
  `"indice"`, `"neg"`, `"no"`, `"llamada"` (con `user=True` si es una `fn` del
  programa), `"y"`, `"o"` y los operadores `+ - * / % ** == != < <= > >=`. **Las
  constantes numéricas sueltas son `float`, no `Expr`.**
- Cada `Expr` y cada sentencia (`BodyStatement`) llevan `pos = (línea, columna)`; las de un
  módulo importado, `(línea, columna, fichero)` (`_tag_positions`).
- **`import nombre`** (`_parse_import`): el módulo se analiza con otro `Parser` que comparte
  las tablas de globales (`_variables`) y funciones (`_functions`) del principal, así que
  todo queda en un solo espacio de nombres; su cuerpo se añade en el punto del `import`.
  Se busca junto al programa y luego en `lib/`; cada módulo se carga una vez y los ciclos
  son error.
- El parser comprueba el número de argumentos de las funciones internas
  (`Parser.FUNCTIONS`), que las variables existan antes de usarse y que las locales de una
  `fn` tengan valor en todos los caminos.
- **Funciones**: cuando el parser encuentra `fn`, se salta el cuerpo y lo lee al final,
  cuando ya conoce todas las globales y funciones. Así se puede llamar a una función antes
  de definirla y dos funciones pueden llamarse entre sí. A cada parámetro y local le
  asigna un hueco (`slot`): los parámetros ocupan 0..n-1, las demás locales los
  siguientes, y a partir de `n_slots` van los contadores de `para`.

### 7.2 `_Code`: instrucciones con posición

`_Code` es una lista de líneas de texto que, además, recuerda para cada línea la posición
del `.soma` que se estaba compilando (`lines.pos`). `_Code.text()` las une añadiendo
`#@l:c`. `_emit_expr` y `_emit_body` actualizan `lines.pos` al entrar en cada expresión
o sentencia y lo restauran al salir.

### 7.3 Expresiones: `_emit_expr`

**Invariante: una expresión deja exactamente un valor en la pila.** El recorrido es el
clásico de una máquina de pila: primero se emiten los argumentos (de izquierda a
derecha) y luego la operación. Por ejemplo `a + b * 2` (con `a`, `b` globales):

```
LOAD_GLOBAL "a"
LOAD_GLOBAL "b"
PUSH_CONST 2.0
MUL
ADD
```

Casos especiales:

- `"var"` → `LOAD_GLOBAL`; `"local"` → `LOAD slot`; un `float` → `PUSH_CONST`;
  `"texto"` → `PUSH_TEXT` con escapes.
- `recuperar(t)`, `recuperar_texto(t)`, `recuperar_similar(t)` → `MEM_RECALL*` con el
  texto en la instrucción si es una constante simple, o por la pila si se calcula.
- Llamada a `fn` del programa → una marca provisional `CALL @nombre`, porque todavía no
  se sabe en qué índice empezará la función (se resuelve en `_finish`).
- Nativas → `NATIVE_CALL idx argc` con la tabla `_NATIVES`.
- `y`/`o` → saltos (cortocircuito):

```
# a y b                       # a o b
<a>                           <a>
JUMP_IF_FALSE L_falso         NOT
<b>                           JUMP_IF_FALSE L_cierto
JUMP_IF_FALSE L_falso         <b>
PUSH_CONST 1.0                NOT
JUMP L_fin                    JUMP_IF_FALSE L_cierto
L_falso: PUSH_CONST 0.0       PUSH_CONST 0.0
L_fin:                        JUMP L_fin
                              L_cierto: PUSH_CONST 1.0
                              L_fin:
```

(Las etiquetas son para leerlo; en el texto real son índices.)

### 7.4 Saltos absolutos: `_jump` y `_land`

Un salto hacia delante no conoce su destino cuando se emite. `_jump(lines, "JUMP_IF_FALSE")`
emite la instrucción sin número y devuelve su posición. Cuando el compilador llega al
destino, `_land(lines, pos)` le añade `len(lines)`, que es el índice de la **siguiente**
instrucción que se va a emitir. Los saltos hacia atrás (bucles) apuntan a
`start = len(lines)` guardado antes de emitir la condición.

Esto solo funciona si **cada elemento de `lines` es exactamente una instrucción** y nunca
se inserta nada delante de algo ya emitido. Si alguna vez necesitas emitir código «antes»
(por ejemplo, un prólogo), hazlo antes de empezar o hazlo al final y salta hasta él.

### 7.5 Sentencias: `_emit_body` y `_emit_statement`

**Invariante: cada sentencia deja la pila como estaba.** Por eso, cuando una
instrucción apila un resultado que la sentencia no usa, el compilador añade `POP`:
`olvidar` → `MEM_FORGET_ID` + `POP`; `x[i] = v` → `SET_INDEX` + `POP`; una llamada usada
como sentencia → `CALL` + `POP`; `ejecutar` → `RUN_SCRIPT` + `POP`. El test
`test_statements_keep_stack_balanced` ejecuta 300 vueltas de casi todas las sentencias y
comprueba que la pila no se desborda.

| Sentencia | Ensamblador |
|---|---|
| `pensar N` | `<N> TICK` |
| `excitar i con x` | `<i> <x> EXCITE` |
| `spikes i` | `<i> SPIKES PRINT` |
| `recordar t [como T] [saliencia = s]` | `<s> MEM_STORE "t" [código]` |
| `recuperar t` / `... limite = k` | `MEM_RECALL "t" PRINT` / `MEM_LIST "t" k PRINT` |
| `recuperar_hibrido t limite = k` | `MEM_RECALL_HYBRID "t" k PRINT` |
| `replay [limite = k]` | `MEM_REPLAY [k] POP` |
| `olvidar id` | `<id> MEM_FORGET_ID POP` |
| `consolidar` | `MEM_CONSOLIDATE POP` |
| `guardar "b"` / `cargar "b"` | `SNAPSHOT_SAVE "b"` / `SNAPSHOT_LOAD "b"` |
| `abrir_sesion "b"` / `cerrar_sesion` | `SESSION_OPEN "b"` / `SESSION_CLOSE` |
| `ejecutar "n"` | `RUN_SCRIPT "n" POP` |
| `en_transaccion { ... }` | `TX_BEGIN ... TX_COMMIT` |
| `x = e` | `<e> STORE_GLOBAL "x"` (o `STORE slot` dentro de `fn`) |
| `x[i] = e` | `<x> <i> <e> SET_INDEX POP` |
| `e` (expresión suelta) | `<e> POP` |
| `retorna e` | `<e> RETURN` |
| `imprimir(a, b)` | `<a> PRINT <b> PRINT` |
| `si c {A} sino {B}` | `<c> JUMP_IF_FALSE Lb; A; JUMP Lfin; Lb: B; Lfin:` |
| `mientras c {A}` | `Lini: <c> JUMP_IF_FALSE Lfin; A; JUMP Lini; Lfin:` |
| `para i en rango(a, b, paso)` | ver 2.2 y `_emit_for` |
| `para x en c` | ver abajo |

**`para x en colección`** (`_emit_for_each`) usa también dos huecos locales: uno para el
índice y otro para la lista que se recorre (que obtiene con la nativa 23). En cada
vuelta compara el índice con `COLLECTION_LEN` de esa lista: la longitud se mira en cada
vuelta, así que también se recorren los elementos que se añadan dentro del bloque.

**Huecos de `para`.** Cada `para` usa los dos primeros huecos libres (`free`, `free+1`) y
pasa `free + 2` a su bloque, de modo que los `para` anidados no se pisan. En el nivel
superior empiezan en 0; dentro de una `fn`, en `n_slots`. Con 32 huecos por marco caben
16 niveles.

### 7.6 Funciones y convenio de llamada: `_finish`

`_finish` añade el `HALT` final y, detrás, cada función:

```
<entrada de f>:
STORE n-1        # saca los argumentos (el último está en el tope)
...
STORE 0
<cuerpo>
PUSH_CONST 0.0   # por si el cuerpo termina sin retorna
RETURN
```

Después sustituye cada marca `CALL @nombre` por `CALL <índice de entrada>`.

El **convenio** es: quien llama apila los argumentos en orden y hace `CALL`; la función
los guarda en sus huecos 0..n-1 y **siempre** deja un valor en la pila al volver. Los
parámetros con valor por defecto se rellenan en el lado del llamante (el parser los
añade como constantes a la llamada).

**Por qué las globales son de solo lectura dentro de una `fn`.** La tesis no define el
ámbito de las variables y se decidió así: asignar dentro de una `fn` crea siempre una
local, para que una función auxiliar que use `i` no cambie la `i` de quien la llama. Para
devolver algo, `retorna`. Las colecciones globales sí se pueden modificar desde dentro
(`agregar(lista_global, x)`), porque eso no reasigna la variable, cambia el objeto.

**`retorna` dentro de `en_transaccion` se rechaza**: saltaría por encima del `TX_COMMIT`
y dejaría la transacción abierta.

### 7.7 Las declaraciones

Antes del cuerpo, `soma_vm_text` emite la red declarada. Si `launch` fija un `dt`
distinto de 0.1, lo primero es `PUSH_CONST dt` + `SET_DT`, porque las sinapsis calculan
sus factores de decaimiento al crearse. Después hay cuatro formas de programa admitidas:

1. **Una neurona** sin sinapsis: `_emit_neuron` + `POP`.
2. **Varias neuronas sin sinapsis y con cuerpo**: todas, y las conexiones las hace el
   cuerpo con `conectar` (es la forma que usan las demos de aprendizaje).
3. **Dos neuronas y una sinapsis** (un «par»): las dos neuronas **sin** `POP` (sus
   índices 0 y 1 se quedan en la pila como `pre` y `post`), luego los parámetros de la
   sinapsis y el opcode que corresponde a su tipo.
4. **Una `network`** (1 a 64 neuronas LIF, como mucho una sinapsis «plantilla»): se
   replica en Python la generación de red de `sim.c: sim_run_network` (sección 8.11).

Sin cuerpo, el programa termina con el `TICK` implícito de la duración de `launch` y la
impresión de los spikes (o un `RECORD_TICK` si hay `record`). Con cuerpo, el cuerpo
sustituye a ese tick implícito.

`_emit_neuron` elige el opcode por tipo: `NEW_NEURON` si la LIF tiene todos los
parámetros por defecto (salvo la corriente), `NEW_NEURON_PARAMS` si no, y
`NEW_NEURON_IZH`, `_ADEX`, `_HH`, `_MULTI2` para los demás modelos. Respeta el orden de
pila que espera cada opcode (está comentado en el código).

### 7.8 Lo que no se admite se rechaza

Regla del proyecto: lo que una vía no soporta se rechaza con un `ValueError` explícito,
**nunca se ignora en silencio**, y hay tests de esos rechazos. En la VM se rechazan, por
ejemplo: `solver` distinto de `euler`; `launch record` junto con cuerpo; redes de más de
64 neuronas, con neuronas no LIF o con `noise_sigma`, `corr_noise_frac`, `adapt_step` o
`event_driven`; textos de memoria con comillas o saltos de línea en sitios donde deben
ser literales (`_quoted`). Si añades algo al lenguaje que la VM no sabe hacer, recházalo
igual.

---

## 8. La red neuronal dentro de la VM

### 8.1 Neuronas

Una **neurona de spikes** es un pequeño sistema con un voltaje de membrana `v` que cambia
con el tiempo según la corriente que recibe. Cuando `v` supera un umbral, la neurona
«dispara» (emite un **spike**) y `v` vuelve a un valor de reinicio. Toda la información
de la red viaja en esos spikes.

La VM tiene cinco modelos, con sus ecuaciones en `neuron.c` (compartidas con la vía C):

| `neuron_kind` | Modelo | Estado | Spike cuando | Notas |
|---|---|---|---|---|
| 0 | LIF (integra y dispara con fugas) | `v` | `v ≥ v_thresh` → `v = v_reset` | `dv/dt = (R·I·10⁻³ − (v − v_rest)) / τ`, Euler |
| 1 | Izhikevich | `v`, `u` | `v ≥ 30` → `v = c`, `u += d` | punto medio (RK2) |
| 2 | AdEx (exponencial adaptativa) | `v`, `w` | `v ≥ v_thresh` → `v = v_reset`, `w += b` | Euler; el exponente se recorta a 50 |
| 3 | Hodgkin-Huxley | `v`, `m`, `h`, `n` | cruce ascendente de 0 mV en cualquier subpaso (`crossed`) | subpasos de ≤ 0.025 ms; corriente en µA/cm² |
| 4 | Multi2 (soma + dendrita) | `v_s`, `v_d` | `v_s ≥ v_thresh` | la corriente sináptica entra por la dendrita; `EXCITE` y la corriente base, por el soma |

Unidades del runtime: ms, mV, pA, MΩ, nS (HH usa µA/cm²). `1 MΩ × 1 pA = 10⁻³ mV`.

**La cuenta del ejemplo de la sección 2.** Para una LIF por defecto con corriente
constante `I`, el voltaje tiende a `v_∞ = -70 + 0.1·I` mV. Con 100 pA, `v_∞ = -60`, por
debajo del umbral (-55): nunca dispara. Con 200 pA, `v_∞ = -50` y el tiempo entre spikes
es `20·ln((v_∞ − v_reset)/(v_∞ − v_thresh)) = 20·ln(25/5) ≈ 32 ms`: unos 3 spikes en 100
ms.

**Cómo se guardan.** La VM no tiene un `struct Neurona` con todo dentro. Tiene **arrays
paralelos**: el elemento `i` de cada array es de la neurona `i`.

```c
LIF *neurons;              /* parámetros LIF (también existe para los otros modelos) */
Izhikevich *izh_neurons;   /* estado Izhikevich (solo se usa si kind == 1) */
AdEx *adex_neurons;
HodgkinHuxley *hh_neurons;
Multi2 *multi_neurons;
int *neuron_kind;          /* qué modelo es cada una */
double *base_ext;          /* corriente propia (EXCITE suma, ACT fija) */
double *base_dend_ext;     /* corriente propia de la dendrita (Multi2) */
double *base_thresh;       /* umbral base (la homeostasis le suma un desplazamiento) */
double *rate_est, *thresh_off;   /* homeostasis */
double *post_act, *theta_arr;    /* BCM */
long *spike_counts;
double *i_syn;             /* corriente sináptica de este paso */
unsigned char *spiked;     /* disparó en este paso */
double *last_pre, *last_post;    /* tiempo del último spike (-1 = nunca) */
double *last_isi;          /* ms entre sus dos últimos spikes (calibrar) */
double *activity;          /* traza de actividad reciente (brotar) */
```

Cada neurona tiene un elemento en **todos** los arrays de modelo, aunque solo use el de
su tipo. Gasta algo de memoria, pero así un índice vale para todo y cambiar el modelo de
un hueco es solo cambiar `neuron_kind`. El `LIF` de cada neurona hace además de almacén
de parámetros comunes: los snapshots guardan de ahí `tau_m`, `v_rest`... para todas las
neuronas, y `crear_neurona(modelo)` los copia.

**Por qué arrays paralelos.** El bucle de paso recorre todas las neuronas y todas las
sinapsis miles de veces por segundo. Tener cada campo contiguo en memoria es lo más
sencillo y lo que hace `sim.c`, cuya dinámica la VM debe reproducir.

### 8.2 Sinapsis

Una **sinapsis** lleva el efecto de un spike de la neurona `pre` a la neurona `post`, con
un retardo. La VM tiene tres clases, distinguidas por `syn_is_basic[e]`:

| `syn_is_basic` | Clase | Estructura | Comportamiento |
|---|---|---|---|
| 0 | química | `ChemicalSynapse synapses[e]` | conductancia de doble exponencial (sube y baja), con peso `w` y plasticidad. Si `nmda = 1`, bloqueo por magnesio |
| 1 | básica | `Synapse basics[e]` | al vencer el retardo entrega la conductancia en un solo paso; sin plasticidad |
| 2 | eléctrica (gap) | `Synapse basics[e]` | corriente `g·(v_pre − v_post)` instantánea, en los dos sentidos |

Arrays por sinapsis: `synapses`, `basics`, `syn_is_basic`, `syn_pre`, `syn_post`,
`syn_decay_g` y `syn_decay_rise` (factores `exp(-dt/τ)` precalculados al crearla, de ahí
que `SET_DT` deba ir antes), `syn_peak` (normalización del pico), `syn_active` (0 =
desconectada), `syn_elig` (traza de elegibilidad) y `syn_rigid` (rigidez).

**La sinapsis química por dentro** (`synapse.c`):

- `chemical_schedule(s, t)` programa la llegada de un spike en `t + delay`.
- `chemical_deliver(s, t)`, cuando vence, suma 1 a `g` y a `g_rise` por cada spike
  pendiente (`chemical_activate`).
- Cada paso `g` y `g_rise` decaen con sus constantes. La conductancia efectiva es
  `conductance · (w / 0.5) · (g − g_rise) / pico`: `g − g_rise` vale 0 al llegar el spike,
  sube hasta un máximo y baja (la forma de doble exponencial), y dividir por el pico hace
  que ese máximo valga exactamente `conductance` nS cuando `w = 0.5`.
- La corriente es `g_efectiva · (inversión − v_post)` en pA. Con inversión 0 mV empuja el
  voltaje hacia arriba (excitadora); con -80 mV, hacia abajo (inhibidora).
- El **peso** `w` está entre `w_min = 0.001` y `w_max = 1`. Empieza en 0.5, que equivale
  a la conductancia indicada; 1 la dobla. Así, aprender (cambiar `w`) escala la fuerza sin
  tocar la conductancia nominal.

**Simplificación a conocer:** la cola de retardo de una sinapsis química guarda un solo
instante de entrega y un contador. Si llega un segundo spike antes de entregar el
primero, se suma al contador y se entrega **en el mismo instante** que el primero
(`chemical_schedule`). Con retardos cortos y frecuencias normales no importa.

### 8.3 Un paso de tiempo: `vm_do_tick`

`TICK n` llama a `vm.c: vm_do_tick(vm, n, -1)`, que repite `n` veces:

```mermaid
flowchart TD
    A["time_ms += dt; tick_count++"] --> B["i_syn = 0 para todas las neuronas"]
    B --> C["Fase 1, por sinapsis:<br/>gap: corriente en los dos sentidos<br/>básica: entrega si vence<br/>química: decae g y g_rise (syn_flush),<br/>entrega si vence, suma corriente;<br/>en triplet/BCM decaen sus trazas"]
    C --> D["Fase 2, por neurona:<br/>homeostasis del umbral (LIF)<br/>actividad BCM<br/>integra un paso con base_ext + i_syn<br/>¿spike? -> spiked, spike_counts++"]
    D --> E["RECORD_TICK: imprime t y v"]
    E --> F["Fase 3, plasticidad según el modo:<br/>0 pairwise · 1 triplet · 2 BCM · 3 recompensa<br/>(y programar la entrega de los spikes pre)"]
    F --> G["Fase 4, por neurona que disparó:<br/>activity, last_isi, last_pre = last_post = t,<br/>spiked = 0"]
    G --> H["Fase 5: poda periódica si toca"]
```

Detalles importantes:

- **Atajo de sinapsis quietas.** Si una química tiene `g == 0`, `g_rise == 0`, nada
  pendiente y, en triplet o BCM, sus trazas (`r_pre`, `r_post`, `r_post2`) también a 0, se
  salta entera. En una red grande casi todas están quietas casi siempre, y esto ahorra la
  mayor parte del trabajo. Es el mismo atajo que en `sim.c`. La condición de las trazas
  importa: un spike post las sube aunque la sinapsis esté quieta, y tienen que seguir
  decayendo (ver el punto 9 de la sección 13).
- **El orden importa.** Primero se calculan todas las corrientes con los voltajes del
  paso anterior, luego se integran todas las neuronas, luego se aplica la plasticidad con
  los spikes de este paso y por último se actualizan los «últimos tiempos». Así, durante
  la plasticidad, `last_pre`/`last_post` todavía son los spikes **anteriores**, que es lo
  que necesitan las reglas STDP. Cambiar este orden cambia los resultados y rompe la
  equivalencia con la vía C.
- **Los spikes `pre` se programan en la fase de plasticidad** (`chemical_schedule` /
  `synapse_schedule`), no en la de integración.
- `last_pre[i]` y `last_post[i]` se actualizan siempre juntos al mismo valor: son el
  último spike de la neurona `i`, visto desde las sinapsis que salen de ella (`pre`) o
  que llegan a ella (`post`).

### 8.4 Plasticidad: modos 0 a 3

**Plasticidad** es que las sinapsis cambien de peso con la actividad: así aprende la red.
`SET_PLASTICITY` (o `plasticity:` en la sinapsis del `.soma`) elige la regla:

- **0, pairwise STDP** (por defecto). STDP es *spike-timing-dependent plasticity*: si
  `pre` dispara poco **antes** que `post` (contribuyó a causarlo), el peso sube
  `A₊·exp(−Δt/τ₊)`; si dispara **después**, baja `A₋·exp(Δt/τ₋)`. Valores por defecto:
  `A₊ = 0.01`, `A₋ = 0.012`, `τ₊ = 20 ms`, `τ₋ = 30 ms`. Se empareja cada spike con el
  último del otro lado y el cambio se multiplica por `vm->dopamine`
  (`chemical_stdp_scaled`).
- **1, triplet STDP.** Usa trazas que decaen (`r_pre`, `r_post`, `r_post2`); las ráfagas
  de la neurona post potencian más que spikes aislados (`chemical_triplet_pre/post`).
- **2, BCM.** El cambio depende de la actividad post frente a un umbral deslizante
  `θ` (`chemical_bcm_post`, con `post_act` y `theta_arr` por neurona).
- **3, por recompensa (R-STDP).** Solo en la VM. Ver 8.6.

Las básicas y las eléctricas no aprenden.

### 8.5 Rigidez: proteger lo aprendido

Cada sinapsis tiene `syn_rigid[e]` entre 0 y 1. Después de cualquier cambio de peso por
plasticidad, `vm.c: vm_apply_rigidity` deshace la parte que la rigidez no admite:
`w = antes + (1 − rigidez)·(w − antes)`. Con rigidez 1 el peso no se mueve. En el
lenguaje se ve como **plasticidad** = 1 − rigidez (`plasticidad(c)`,
`fijar_plasticidad(c, f)`).

**Por qué se guarda la rigidez y no la plasticidad.** Porque los arrays nuevos nacen a
cero (`vm_grow_array` rellena con ceros y los snapshots antiguos no tienen la columna),
y así el valor por defecto, 0, significa «aprende del todo» en cualquier sinapsis nueva
sin tener que acordarse de inicializarla.

### 8.6 Aprender por recompensa

Con STDP normal, la red aprende correlaciones, no si lo que hizo estuvo bien. Para
aprender de premios y castigos, el modo 3 separa dos cosas:

1. **La traza de elegibilidad** (`syn_elig[e]`). En cada paso decae
   (`exp(−dt/τ)`, con la `τ` de `aprender_con_recompensa(τ)`) y, cuando hay un par de
   spikes, suma el cambio que habría hecho el STDP pairwise (`chemical_stdp_delta`),
   **sin** aplicarlo. Es una memoria de «quién ha participado hace poco».
2. **La recompensa.** `recompensar(r)` (`vm.c: vm_reward`) hace, para cada sinapsis que
   aprende: `w += r · (1 − rigidez) · traza`, recorta `w` a `[w_min, w_max]` y pone la
   traza a cero. Devuelve la suma de los cambios.

Decisiones y su porqué (CLAUDE.md, ola de recompensa):

- **Solo aprenden las químicas excitadoras** (inversión > -60 mV, `vm_learns_by_reward`).
  Premiar una inhibidora reforzaría justo lo que frena la respuesta premiada.
- **La traza usa el STDP completo, también la parte anticausal** (la que debilita). Se
  probó solo con la causal y aprendía peor (15-16 de 20 frente a 20 de 20 en 20
  semillas): premiaba también a la respuesta que no ganó.
- **La duración de la traza debe cubrir el retraso del premio.** Con un premio un segundo
  tarde, la demo aprende con 1000 ms y no con 200.
- **El modo no se guarda en el snapshot**: tras `cargar` hay que volver a llamar a
  `aprender_con_recompensa`.

### 8.7 Homeostasis y poda

- **Homeostasis** (`SET_HOMEOSTASIS objetivo eta tau`, solo LIF): cada neurona estima su
  frecuencia de disparo (`rate_est`, media exponencial) y desplaza su umbral
  (`thresh_off`, entre -10 y +10 mV) para acercarse al objetivo: si dispara demasiado, el
  umbral sube.
- **Poda periódica** (`SET_PRUNING periodo umbral`): cada `periodo` pasos desconecta las
  químicas con `w ≤ umbral`.

### 8.8 Crecimiento: una red que cambia de tamaño

Desde la ola de crecimiento, la red puede ganar neuronas y sinapsis mientras funciona.

**Arrays dinámicos.** Los arrays por neurona y por sinapsis crecen bajo demanda
(`vm_reserve_neurons`, `vm_reserve_synapses`: empiezan en 16 y 32 y se duplican, con
tope en `VM_MAX_NEURONS` y `VM_MAX_SYNAPSES`). Para no olvidar ninguno al reservar o
liberar, la lista de arrays está en dos macros:

```c
#define VM_NEURON_ARRAYS(X)  X(neurons) X(izh_neurons) ... X(last_isi)
#define VM_SYNAPSE_ARRAYS(X) X(synapses) X(basics) ... X(syn_rigid)
```

`vm_reserve_*` y `vm_free_network` las expanden para hacer lo mismo con cada campo. Esta
técnica se llama *X-macro*. **Regla: un array nuevo por neurona o por sinapsis se declara
en `struct Vm` y además en la macro correspondiente.** Si solo lo declaras en el `struct`,
no se reservará y escribirás fuera de memoria.

**Trampa:** reservar puede mover los arrays con `realloc`. No guardes un puntero a un
elemento (`LIF *n = &vm->neurons[i]`) y luego llames a algo que pueda crear neuronas;
vuelve a calcular la dirección después.

Las funciones del lenguaje:

- `crear_neurona([modelo])` (`vm_create_neuron`): neurona nueva en reposo, sin corriente
  propia, con el modelo y los parámetros de la neurona `modelo` (sin el ajuste de
  homeostasis) o LIF por defecto.
- `conectar(pre, post, nS [, retardo])` (`vm_connect`): química con τ 0.5/5 ms; con `nS`
  negativo es inhibidora (inversión -80 mV). Solo puede haber una sinapsis viva por
  pareja. **Reutiliza el hueco de una sinapsis desconectada**, y si hay una de la misma
  pareja, ese precisamente: los snapshots guardan una fila por pareja `(pre, post)`, y dos
  filas de la misma pareja chocarían.
- `desconectar(c)` (`vm_disconnect`): marca `syn_active = 0`, borra su estado y suma uno a
  `n_dead`. **Los números de sinapsis de las demás no cambian** (no se compacta el array),
  pero el de una desconectada puede pasar a otra nueva.
- `podar(minimo)`: desconecta las químicas con peso menor que `minimo`.
- `brotar(desde, hacia, n, nS)` (`vm_sprout`): *sinaptogénesis hebbiana*. Para cada
  pareja posible aún no conectada calcula el producto de sus actividades recientes
  (`vm_activity`: cada spike suma 1 y decae con τ = 100 ms) y conecta las `n` parejas con
  más actividad conjunta, con retardo 1 ms. Si una de las dos lleva calladas unos 0.5 s
  (`VM_SPROUT_MIN_ACTIVITY`), no brota. Hay que llamarla justo después de estimular.
- Las neuronas no se eliminan (pendiente declarado).

### 8.9 `calibrar` y `aprender_caso`: aprender sin olvidar

El problema: una red que aprende por recompensa tiende a **olvidar** lo viejo cuando
aprende algo nuevo que comparte entradas. Y no puede aprender una combinación cuya
respuesta no es la suma de las partes (la señal 0 pide la respuesta 2, la señal 1
también, pero las dos juntas piden la 3). La solución de esta ola es crear, cuando hace
falta, una neurona «detector» para esa combinación y proteger lo aprendido.

**`calibrar(neurona)`** (`vm.c: vm_calibrate`) ajusta las conexiones excitadoras que
llegan a una neurona para que dispare **con todas sus entradas a la vez, pero no si falta
alguna**:

1. Necesita saber a qué ritmo disparan las entradas: usa `last_isi` de cada neurona pre.
   Si alguna no ha disparado dos veces, error («estimula antes sus entradas»).
2. Prueba en una copia aislada (`vm_probe`): crea temporalmente una neurona igual, simula
   500 ms con las entradas disparando a su ritmo y cuenta spikes; luego la quita. No
   altera la red real.
3. Quita la entrada más lenta (el grupo incompleto que más empuja) y busca la mayor
   conductancia con la que ese grupo **no** consigue hacerla disparar: subiendo desde
   0.001 nS multiplicando por 1.5 hasta que dispare, y después 20 pasos de bisección.
   **Por qué subiendo desde abajo y no bisección directa:** con mucha corriente algunos
   modelos (HH) se bloquean y dejan de disparar, y una bisección directa tomaba esa zona
   por «no hay solución».
4. Toma el 95 % de ese valor y comprueba que con **todas** las entradas sí dispara. Si
   es así, fija esas sinapsis: `w = w_max`, conductancia ajustada para que el efecto sea
   el hallado, y rigidez 1. Devuelve los nS, o 0 si no hay valor que sirva.

**`aprender_caso(casos, entradas, salidas, r [, nS])`** (`vm.c: vm_learn_case`) sustituye
a `recompensar` en un ensayo:

1. Ordena las entradas y quita repetidas. La **clave** del caso es el texto de esa lista,
   por ejemplo `"[0, 1]"`; las de cada entrada suelta son `"[0]"`, `"[1]"`.
2. Busca si ya hay una neurona detector para ese conjunto (`vm_find_detector`): una
   neurona cuyas entradas excitadoras **fijas** (rigidez 1) son exactamente esas.
   **Por qué buscarla en la red y no en una tabla:** así vale también tras cargar un
   snapshot, sin guardar nada aparte.
3. Si hay detector, **protege**: pone a cero la traza de las conexiones directas
   entradas → salidas, para que practicar el caso no las cambie.
4. **Premia la sorpresa**: aplica `recompensar(r − esperado)`, donde `esperado` es la
   media móvil de recompensas de ese caso guardada en el diccionario `casos` (empieza en
   0 y se actualiza con tasa 0.2).
5. **Crece** si: hay más de una entrada, no hay detector, ha fallado (`r ≤ 0`) y el
   conjunto va claramente peor que la media de sus partes (`media − partes < −0.5`). Crea
   una neurona como la primera entrada, la conecta desde cada entrada, la calibra y la
   conecta a todas las salidas con `nS` (si no se indica, 4 veces la conexión directa más
   fuerte, para que pueda imponerse a ella; 60 nS si no hay ninguna). Si no se puede
   calibrar, deshace lo creado.
6. Devuelve el número de la neurona creada, o -1.

Decisiones y su porqué (CLAUDE.md):

- **Crecer comparando medias, no por una sorpresa puntual**: un tropiezo en algo ya
  sabido creaba neuronas de más.
- **Proteger por casos, no congelar**: congelar las conexiones directas acierta algo más,
  pero si cambian dos reglas se queda en el 70 % frente al 89 %.
- Resultado medido con 40 semillas nuevas: entradas sueltas 97.4 % y parejas 93.4 %,
  frente a 49.4 % y 65.5 % solo con `recompensar`.

### 8.10 `syn_flush`: el corte de los números desnormales

En `synapse.h`:

```c
#define SYN_FLUSH 1e-200
static inline double syn_flush(double x)
{
    return (x < SYN_FLUSH && x > -SYN_FLUSH) ? 0.0 : x;
}
```

Un decaimiento exponencial (`g = g · 0.98` en cada paso) nunca llega a cero: tras unos
segundos sin actividad, `g` se hace tan pequeño que entra en la zona de los números
**desnormales** (más pequeños que ~2.2·10⁻³⁰⁸), que el procesador opera unas 100 veces más
despacio. En el diálogo de la VM eso era el 90 % del tiempo de ejecución. Por debajo de
10⁻²⁰⁰ se da el valor por terminado y se pone a 0.

Dos efectos buenos: un número tan pequeño no cambia ni un bit de ningún voltaje ni
peso, así que no altera resultados (se comprobó bit a bit en 25 configuraciones de red y
de pares, y con una conversación completa del diálogo, que pasó de 40 s a 6 s); y una
sinapsis que vuelve a exactamente 0 entra otra vez en el **atajo de sinapsis quietas**
(8.3). Se aplica a `g`, `g_rise` y las trazas de
triplet, en la VM y en `sim.c`, y a la traza de elegibilidad, que solo existe en la VM.

### 8.11 Equivalencia C↔VM: la invariante principal

Una misma red declarada en `.soma` debe producir **exactamente los mismos spikes** por
la vía C y por la VM. No «parecidos»: los mismos conteos por neurona. Es la invariante
principal del proyecto, por dos razones:

- La vía C está validada contra simuladores externos (Brian2 y NEURON). Si la VM coincide
  con la vía C, hereda esa validación.
- Es la forma de detectar errores sutiles en cualquiera de las dos: si divergen, una de
  las dos está mal.

Cómo se consigue:

- Las **ecuaciones** por paso son las mismas funciones (`neuron.c`, `synapse.c`).
- La **generación de la red** se replica en Python: `vm_codegen.py` tiene un espejo del
  generador aleatorio xorshift64\* de `sim.c` (`_Rng`), consume los números aleatorios en
  **el mismo orden**, genera las mismas topologías (`random`, `spatial`, `smallworld`,
  `scalefree`, `layered`), la misma heterogeneidad por neurona y sinapsis (con otro
  generador sembrado igual que en C) y el mismo reparto de neuronas inhibidoras
  (`_is_inhibitory`). El resultado son instrucciones `NEW_NEURON_PARAMS` y
  `NEW_SYNAPSE_*` con los valores ya calculados.
- El **bucle de paso** de la VM (`vm_do_tick`) sigue el mismo orden de fases que el de la
  red en `sim.c`.

**Consecuencia práctica:** cambiar la generación o la dinámica de red en `sim.c` obliga
a cambiar su espejo en `vm_codegen.py` y/o `vm_do_tick`. Los tests
`test_vmrun_network_matches_c_path`, `test_vmrun_network_topologies_match_c`,
`test_vmrun_network_dynamics_match_c` y `test_launch_record_network_matches_c_exactly`
lo comprueban: si uno falla tras tu cambio, no lo «arregles» cambiando el número
esperado; busca qué rompió la equivalencia.

El modo 3 (recompensa), el crecimiento y `aprender_caso` no existen en la vía C (no hay
cuerpo que recompense), así que no forman parte de la equivalencia; los modos 0 a 2 sí.

---

## 9. La memoria persistente (SQLite)

### 9.1 Por qué SQLite, y cómo se enlaza

La memoria de Soma tiene que sobrevivir al proceso: lo que el programa aprendió hoy debe
estar mañana. SQLite es una base de datos completa en un solo fichero, sin servidor, con
transacciones, búsqueda de texto completo (FTS5) y extensiones (vec0 para vectores).

**La rareza del enlace.** En la máquina donde se desarrolla no está instalado el paquete
de desarrollo de SQLite (`libsqlite3-dev`), que trae la cabecera `sqlite3.h` y el enlace
simbólico `libsqlite3.so`. Solo está la biblioteca de ejecución `libsqlite3.so.0`. Por
eso:

- `vm.c` **no** incluye `sqlite3.h`: declara a mano, al principio del fichero, solo las
  funciones que usa (`sqlite3_open`, `sqlite3_prepare_v2`, `sqlite3_step`...) y las
  constantes (`VM_SQLITE_OK` = 0, `VM_SQLITE_ROW` = 100, `VM_SQLITE_DONE` = 101...).
- El `Makefile` enlaza con `-l:libsqlite3.so.0` (el nombre exacto del fichero) en vez de
  `-lsqlite3`.
- **Si usas una función de SQLite nueva, declara su prototipo arriba en `vm.c`**, copiado
  exactamente de la documentación de SQLite. Un prototipo mal copiado compila y falla en
  ejecución.

Con `libsqlite3-dev` instalado bastaría `#include <sqlite3.h>` y `-lsqlite3`.

### 9.2 Abrir la base de datos: `vm_create_internal`

Al crear la VM se abre (o crea) la base de datos y se lleva a la forma actual. El **orden
importa**:

```mermaid
flowchart TD
    A["sqlite3_open (o _v2 en solo lectura)"] --> B["vm_try_load_vec0<br/>carga extensions/vec0.so si existe"]
    B --> C{"¿solo lectura?"}
    C -- sí --> Z["PRAGMA foreign_keys=ON; fin"]
    C -- no --> D["1. Migraciones de forma literal previas<br/>vm_migrate_engrams_literal (text/score -> contenido/saliencia)<br/>vm_migrate_core_literal (brains/sessions...)"]
    D --> E["2. CREATE TABLE IF NOT EXISTS de todo el esquema<br/>+ FTS5 + triggers (DROP y CREATE en cada apertura)"]
    E --> F["3. Lista de ALTER TABLE ... ADD COLUMN<br/>(si la columna ya existe, falla y se ignora)"]
    F --> G["4. vm_migrate_prototype_tables, vm_migrate_aplicada_en<br/>(reconstrucciones transaccionales)"]
    G --> H["5. Índice idx_recalls_session<br/>(después de migrar recalls)"]
    H --> I["6. Backfills: vm_embed_ensure_current,<br/>vm_backfill_vectors, FTS5, tabla vec0"]
    I --> J["7. schema_migrations"]
    J --> Z
```

**Por qué este orden:**

- Las migraciones «literales» renombran columnas y reconstruyen tablas de versiones
  antiguas; tienen que ir **antes** del `CREATE`, o el `CREATE IF NOT EXISTS` no haría nada
  (la tabla ya existe) y las consultas nuevas fallarían.
- Los `ALTER TABLE ADD COLUMN` añaden columnas que faltan a bases de datos de cortes
  anteriores. Son idempotentes en la práctica: si la columna ya existe, SQLite da error y
  se ignora.
- Las reconstrucciones de `vm_migrate_prototype_tables` necesitan las columnas añadidas.
- El índice `idx_recalls_session` usa la columna `session_id` de `recalls`, que en una
  base de datos vieja solo existe después de migrar. Cuando estaba en el `CREATE` del
  esquema, abrir una base vieja fallaba con «no such column: session_id».
- Los **backfills** (rellenos) calculan datos derivados (vectores, índice FTS, vec0) para
  filas que no los tienen: van al final, cuando la forma de las tablas ya es la buena.

Todo es **idempotente**: abrir una base de datos ya migrada no cambia nada. Las
reconstrucciones de tablas son transaccionales (si fallan, rollback) y se hacen con las
claves foráneas desactivadas durante el movimiento.

### 9.3 El esquema

Tablas principales (las crea `vm_create_internal`):

| Tabla | Para qué |
|---|---|
| `engrams` | los recuerdos: `id`, `contenido`, `saliencia`, `brain_id`, `tipo` (episodica, semantica, procedimental, asociativa, identidad, emocional), `procedencia` (`session:N` si había sesión), `veces_acceso`, `ultimo_acceso`, `creado_en` |
| `engrams_fts` | índice de texto completo FTS5 sobre `contenido`, mantenido por triggers |
| `engram_vectors` | el vector de 64 dimensiones de cada engrama, como BLOB de floats |
| `engram_dims` | índice invertido: qué dimensiones del vector no son cero, por engrama |
| `engram_vec` | tabla virtual vec0 con los mismos vectores, para búsqueda de vecinos (solo si la extensión cargó) |
| `embed_meta` | versión del algoritmo de vectores (`algo_version`, `vec0_version`) |
| `engram_links` | enlaces asociativos entre engramas (`MEM_LINK`) |
| `recalls` | registro de cada recuperación: consulta, límite, candidatos y elegidos (JSON), sesión |
| `consolidations` | auditoría de olvidar/consolidar/replay |
| `snapshot_neurons`, `snapshot_synapses` | la red guardada por nombre (lo que lee `cargar`) |
| `brains` | cada «cuerpo» con su `version` (control optimista) |
| `sessions` | sesiones: cuerpo, inicio, fin, estado (`abierta`, `cerrada`, `abortada`), versión de inicio, pid, host |
| `bodies`, `layers`, `neurons`, `synapses`, `plasticity_rules` | registro declarativo de la red guardada, en la forma del Apéndice B de la tesis (no se usa para cargar) |
| `scripts`, `script_versions` | scripts guardados con historial, hash, padre y autor |
| `metrics`, `audit_log` | observabilidad: métricas de snapshot y registro de acciones |
| `schema_migrations` | migraciones aplicadas |

### 9.4 Guardar un engrama

`MEM_STORE` → `vm.c: vm_mem_store`:

1. `INSERT INTO engrams(...)` con el texto, la saliencia, el cuerpo (el de la sesión
   abierta o `'default'`), el tipo, la procedencia (la sesión) y su **fuente**: la
   actual (`vm->fuente`, que fija la nativa 46 `fuente`; una persona, un sensor…) o
   `NULL`. La memoria episódica de una conversación (`interlocutor`, `recuerdos`…) es
   código Soma encima de esto: `lib/episodica.soma`.
2. El trigger `trg_engrams_fts_ai` añade el texto a `engrams_fts`.
3. `vm_store_vector` calcula el vector del texto (9.5) y, en una transacción, lo guarda
   en `engram_vectors`, sus dimensiones no nulas en `engram_dims` y, si existe, en
   `engram_vec` (vec0).

**Memoria episódica (diciembre de 2026).** La columna `quien` no está en el Apéndice B
de la tesis: es una extensión. No se usó `procedencia` porque ya guarda la sesión y
mezclar las dos cosas obligaría a analizar texto para consultar. Se añade con un
`ALTER TABLE` que corre **después** de las migraciones literales, porque esas rehacen
`engrams` con sus columnas y la perderían. Las consultas por tiempo (nativas 48–50,
`vm_native_episodic`) se hacen en SQL con `date(creado_en, 'localtime')` y
`julianday(...)`: el día lo decide la zona horaria del equipo. Las filas antiguas con
tiempo simulado (un número, no una fecha ISO) se excluyen con `LIKE '____-__-__T%'`,
porque SQLite tomaría ese número por un día juliano.

Detalle de vec0 aprendido a la fuerza: el `rowid` de vec0 debe enlazarse con
`sqlite3_bind_int64`. Con `bind_double` la escritura falla **en silencio**.

### 9.5 Vectores: el embedding por hashing y el externo

Un **embedding** es una lista de números que representa un texto de forma que textos
parecidos den vectores parecidos (coseno alto). La VM tiene dos fuentes
(`vm.c: vm_embed_text`):

- **Embedder externo**, si la variable de entorno `SOMA_EMBED_CMD` tiene un comando: se
  ejecuta con `/bin/sh -c`, recibe el texto por la entrada estándar y debe escribir 64
  números separados por espacios. La VM los normaliza. Si falla cualquier cosa, se usa
  el interno. Es configuración de confianza del operador; un script no la controla.
- **Hashing interno (versión 3)**: sin dependencias. Normaliza el texto
  (`lexicon.c: lex_normalize`: minúsculas, sin tildes, signos como espacios); cada palabra
  suma ±1 en una de las 64 dimensiones (elegida con el hash FNV-1a de la palabra) y cada
  trigrama de letras suma ±0.5 (así «gato» y «gatos» se parecen). Luego se normaliza.
  **No entiende significado**: su coseno es casi ruido para decidir si dos frases hablan
  de lo mismo, así que no se usa como umbral (sí como desempate).

**Cambiar el hashing exige subir `VM_EMB_ALGO_VERSION`** (ahora `"3"`). Al abrir la base,
`vm_embed_ensure_current` ve que la versión guardada en `embed_meta` es otra, recalcula
todos los vectores y dimensiones, y se rehace `engram_vec` entero (vec0 no admite
`INSERT OR REPLACE`: falla en silencio). Si los vectores venían de un embedder externo,
esa primera apertura debe tener `SOMA_EMBED_CMD` puesto, o se recalcularán con hashing.

### 9.6 Recuperar

**Cada cuerpo solo ve su memoria.** `vm.c: vm_brain` da el cuerpo actual: el de la
sesión abierta o `"default"`. `MEM_STORE` guarda en él y todas las búsquedas filtran por
`brain_id`: la literal y las de FTS5 en el propio SQL (un `JOIN` con `engrams`); los
vecinos de vec0 y de `engram_dims`, que no saben de cuerpos, se descartan en la etapa de
reordenar (`WHERE e.id=?1 AND e.brain_id=?2`). `MEM_FORGET` (por saliencia) y
`MEM_CONSOLIDATE` (`GROUP BY brain_id, contenido`) tampoco cruzan cuerpos. `vm_cand_sql`
enlaza `?2` con el cuerpo actual si la consulta lo usa.

Hay tres maneras de buscar, de más literal a más «semántica»:

**Literal** (`MEM_RECALL`, `MEM_RECALL_TEXT`, `MEM_LIST`; `vm.c: vm_find_literal`).
Recorre los engramas del más reciente al más antiguo y se queda con los que **contienen**
el texto buscado, sin distinguir mayúsculas (también en letras con tilde, porque compara
tras `lex_lowercase`), pero sí tildes: «ano» no encuentra «año». No usa `LIKE` porque
`LIKE` solo ignora mayúsculas en ASCII y trata `%` y `_` como comodines. Actualiza
`veces_acceso`/`ultimo_acceso` y registra la búsqueda en `recalls`.

**Híbrida** (`MEM_RECALL_HYBRID`; `vm.c: vm_mem_recall_hybrid`), en dos etapas:

1. **Candidatos** por el primer índice que dé algo: FTS5 (cada palabra entre comillas,
   con prefijo `*` si tiene 3 letras o más, unidas con `OR`); si no hay, los 500 vecinos
   más cercanos en vec0; si no, los engramas que comparten alguna dimensión en
   `engram_dims`; si tampoco, todos.
2. **Reordenar** con `0.7·(coseno+1)/2 + 0.3·(1 si contiene el texto literal)`. Imprime
   las `k` mejores puntuaciones.

**Por relación** (`MEM_RECALL_SIMILAR`, `recuperar_similar`;
`vm.c: vm_mem_recall_similar`). Es la que usan los diálogos. Busca el recuerdo que mejor
**cubre las palabras** de la pregunta, usando el léxico:

1. Analiza la consulta con `lex_query_new`: se queda con las palabras con contenido (si
   no hay ninguna, como en «quién soy», con todas).
2. **Candidatos**: recorre el **vocabulario** del índice FTS5 (una tabla virtual
   `fts5vocab` temporal) y se queda con las palabras que el léxico relaciona con alguna de
   la consulta (`lex_query_match` > 0). Busca en FTS5 los engramas que las contienen: las
   coincidencias directas (parecido ≥ 0.65) en una consulta y los sinónimos en otra, para
   que el límite de 1000 palabras por consulta no deje fuera las directas. Con embedder
   externo y vec0 añade además los 500 vecinos vectoriales; con embedder externo y sin
   vec0, revisa todos los engramas del cuerpo actual.
3. **Puntuar** cada candidato: para cada palabra de la consulta, el mejor parecido con
   alguna palabra del engrama; se promedian. Hay relación si ese promedio es > 0, o (solo
   con embedder externo) si el coseno llega a `SOMA_SIMILAR_MIN` (0.5 por defecto). Se
   suma el coseno multiplicado por 1 con embedder externo y por 0.01 con hashing (solo
   desempata).
4. Gana la puntuación más alta; en empate, el más reciente. Si nada se relaciona,
   devuelve `""`.

**El léxico** (`lexicon.c`) responde a «¿estas dos palabras son la misma o están
relacionadas?» con un número:

| Parecido | Cuándo |
|---|---|
| 1 | la misma palabra (sin mayúsculas ni tildes) |
| 0.9 | otra forma de la misma: plural, conjugación (`llamo`/`llamas`) |
| 0.7 | parecen compartir raíz, pero el léxico no conoce ninguna de las dos |
| 0.6 | sinónimos (`coche`/`automóvil`) |
| 0 | nada |

Sabe los **lemas** con un autómata compacto (`extensions/lexico_es.bin`) y los
sinónimos con dos ficheros de texto (`sinonimos_es.txt`, generado, y
`sinonimos_extra_es.txt`, editable a mano sin recompilar). Si dos palabras pueden ser
nombres, sus lecturas verbales no cuentan («libro» y «libre» coinciden en el verbo
«librar», pero nadie se refiere a eso). Se busca en `SOMA_LEXICO_DIR` (si está puesta, solo
ahí), y si no, en `../extensions` junto al ejecutable y en `./extensions`. Sin datos,
solo reconoce plurales y terminaciones. `lex_query_match` es la **única** definición de
«palabras relacionadas» en todo el proyecto: la usan `recuperar_similar` y `parecido`.

**`parecido(a, b)`** (nativa 42, `vm.c: vm_native_similar`) expone ese mismo número al
lenguaje. Una excepción: las palabras con **tilde diacrítica** (`qué`, `cómo`, `té`,
`tú`, `más`...) solo se parecen a sí mismas, porque el léxico compara sin tildes y «cómo»
pasaría por «como», de comer (`vm_is_diacritic_word`).

### 9.7 Registro de recuperaciones, replay, olvido y enlaces

- Cada recuperación inserta una fila en `recalls` con los ids candidatos y elegidos en
  JSON (`vm_log_recall`, `vm_log_hits`).
- **`MEM_REPLAY [k]`** imita la consolidación de la memoria durante el sueño: cuenta
  cuántas veces se recuperó cada engrama (leyendo `elegidos_json` con `json_each`), elige
  una muestra sin reemplazo con probabilidad proporcional a ese número (por defecto el
  10 % de los distintos, mínimo 1), y sube su saliencia `0.05 × recuperaciones`, con tope
  1. Usa su propio generador aleatorio (`replay_rng`), separado del de `azar()`.
- `MEM_FORGET umbral` y `MEM_FORGET_ID id` borran engramas (y limpian `engram_vec`);
  `MEM_CONSOLIDATE` borra duplicados exactos dejando el más reciente. Los tres apuntan la
  operación en `consolidations` y `audit_log`.

### 9.8 Snapshots: guardar y cargar la red

`guardar "b"` → `vm.c: vm_snapshot_save`. En una transacción (salvo que ya haya una
abierta), borra el snapshot anterior de ese nombre e inserta una fila por neurona en
`snapshot_neurons` (parámetros y estado de todos los modelos, corriente base, conteo de
spikes) y una por sinapsis en `snapshot_synapses` (incluidas las desconectadas, con
`active = 0`, y la `rigidez`). Antes comprueba que ningún voltaje sea infinito o NaN
(una corriente excesiva puede hacerlo), porque eso no se podría volver a cargar. Además
rellena el registro declarativo (`bodies`, `layers`, `neurons`, `synapses`,
`plasticity_rules`) y unas métricas.

`cargar "b"` → `vm.c: vm_snapshot_load`. Sustituye neuronas y sinapsis por las guardadas.
Importante saber qué **no** se guarda ni se restaura:

- el `dt` (los factores de decaimiento se recalculan con el `dt` actual de la VM: fija
  el `dt` antes de cargar), el modo de plasticidad, la dopamina, la homeostasis;
- las trazas de elegibilidad, los spikes pendientes de entregar, los tiempos del último
  spike, `last_isi` y la actividad reciente (tras cargar, `calibrar` necesita volver a
  estimular las entradas);
- los parámetros STDP de cada sinapsis (vuelven a los de por defecto);
- las variables del programa y el diccionario `casos` de `aprender_caso` (si los
  necesitas, guárdalos tú, por ejemplo como engrama; así lo hace
  `examples/vm_dialogo_aprende_demo.soma` con su «apunte»).

Cada sinapsis se guarda con su número (`syn_idx`, que es también la clave de la tabla
junto con el cuerpo) y se carga en ese orden, así que **los números no cambian** y una
misma pareja puede tener una sinapsis básica y una química. Hasta diciembre de 2026 la
clave era la pareja `(brain, pre, post)`: no cabían dos sinapsis en una pareja y al
cargar se reordenaban por `(pre, post)`. Una base de datos antigua se migra al abrirla
(`vm_migrate_snapshot_syn_idx`) y cada sinapsis recibe el número que le daba la carga
antigua, para que cargarla dé la misma red que antes.

El registro declarativo (tabla `synapses` del Apéndice B) sigue con `UNIQUE (pre, post)`,
como manda la tesis: si una pareja tiene dos sinapsis, se registra la primera
(`INSERT OR IGNORE`). Lo que `cargar` lee es el snapshot, que las tiene todas.

Los engramas no forman parte del snapshot: están siempre en la base de datos.

### 9.9 Sesiones y transacciones

Una **sesión** marca que un proceso está trabajando con un cuerpo (`brain`). Sirve para
que dos procesos no escriban a la vez sobre el mismo cuerpo sin enterarse:

- `SESSION_OPEN "b"` (`vm_session_open`): primero aborta las sesiones `abiertas` de ese
  cuerpo que pertenecen a un proceso de esta misma máquina que ya no existe
  (`vm_abort_dead_sessions`: `kill(pid, 0)` falla con `ESRCH`), porque esas ya nunca se
  cerrarían. Si aún queda alguna abierta (de un proceso vivo, o de otra máquina, donde no
  se puede comprobar), falla («conflicto al abrir»). Si no, crea la fila del cuerpo en
  `brains` si falta, **lee** su `version` y crea la sesión (con pid y host).
- Al destruir la VM (`vm_destroy`), una sesión que el programa dejó abierta (falló o no
  llamó a `cerrar_sesion`) se marca `abortada` (`vm_abort_open_session`).
- `TX_COMMIT` con sesión abierta hace **control optimista**:
  `UPDATE brains SET version = version + 1 WHERE id = b AND version = <la leída al abrir>`.
  Si no cambió ninguna fila es que otro proceso confirmó antes: rollback y error
  `conflicto de version optimista`.
- `SESSION_CLOSE` hace rollback si quedó una transacción abierta y marca la sesión como
  `cerrada`.

Son dos defensas complementarias: el conflicto al abrir detecta el caso normal (alguien
está usando el cuerpo) y el control optimista protege la carrera entre abrir y
confirmar.

`TX_BEGIN`/`TX_COMMIT`/`TX_ROLLBACK` son transacciones de SQLite normales: lo que se hace
dentro se guarda todo o nada. `en_transaccion { ... }` las usa.

### 9.10 Scripts y sandbox

Un **script** es un programa de la VM (ensamblador de texto) guardado en la base de
datos con nombre, versión e historial: `soma_sim script-save DB NOMBRE FICHERO [AUTOR]`
(`vm_script_save_ex`). Cada versión guarda la fuente, su hash FNV-1a, el hash de la
versión anterior (`padre_hash`) y el autor (`SOMA_AUTHOR` o «unknown»): la
**procedencia**, para saber siempre quién escribió qué y de qué versión viene.

Ejecutarlo (`ejecutar "n"` → `RUN_SCRIPT`, o `soma_sim script-run DB NOMBRE`) pasa por
`vm.c: vm_sandbox_run`, que lo aísla en un **proceso hijo**:

1. Busca el binario `soma_sim` (el propio, `SOMA_SIM_BIN`, o uno junto al ejecutable).
2. Lee la última versión del script y la escribe en un fichero temporal.
3. `fork()`. En el hijo: límite de CPU (`RLIMIT_CPU`), límite de memoria
   (`RLIMIT_AS` = 1 GiB, salvo en compilaciones con ASan, que necesita reservar mucha
   memoria virtual), sin volcados de memoria, la entrada estándar a `/dev/null` (si se
   lanza desde un programa) y la salida a un tubo. Luego ejecuta
   `soma_sim vm-sandbox-child FICHERO DB`, que abre la base **en solo lectura**.
4. El padre lee la salida mientras espera y guarda hasta 64 KB: lo que no cabe lo lee y
   lo descarta (si dejara de leer, el hijo se quedaría bloqueado escribiendo) y la salida
   termina con `[salida recortada]`. Si pasa del tiempo (5 s desde `ejecutar`), mata al
   hijo con `SIGKILL`.

**Por qué un proceso aparte.** Un script recuperado de la memoria puede venir de
cualquier sitio. En otro proceso, con límites y la base en solo lectura, no puede
escribir memoria, ni agotar la máquina, ni colgar al programa que lo llama.
**Por qué sin entrada estándar desde `ejecutar`**: el hijo heredaba la entrada y se
llevaba las líneas que el usuario escribía para el programa principal.

#### Procesos (diciembre de 2026)

La primitiva `proceso(cmd, args, permiso, tiempo [, descripcion])` (nativa 51,
`vm_native_tool`) también lanza un proceso hijo, pero de **otro programa**, no de
`soma_sim`. Comparte con el sandbox la espera con tiempo límite y la lectura de la
salida (`vm_child_collect`: lee aunque el buffer esté lleno para que el hijo no se
bloquee, y recorta a 64 KB). La lista blanca de herramientas de un asistente no está
aquí: es código Soma (`lib/herramientas.soma`). Lo que está en el runtime es lo que un
programa no debe poder saltarse:

- **Sin shell**: `execvp` con `cmd` partido por espacios y los argumentos como
  elementos sueltos de `argv`. No hay intérprete que expanda `;`, `$(…)` o comodines.
- **Confirmación** (`permiso = "confirmar"`): se pregunta por `/dev/tty`, nunca por la
  entrada estándar, que el programa puede estar leyendo de otro sitio. Sin terminal de
  control, se deniega (código -1).
- **Límites**: `RLIMIT_CPU` según `tiempo`, sin volcados de memoria, entrada
  `/dev/null`, y `SIGKILL` al vencer el tiempo (código -2).
- **Rastro**: cada llamada va a `audit_log` (`accion = 'proceso'`, `objeto` = el
  comando, detalle con `permitido` y `codigo`).
- **Nada desde el sandbox**: `vm->readonly` marca la VM del hijo del sandbox (base en
  solo lectura) y ahí `proceso` falla. Un script recuperado de la memoria no puede tocar
  el sistema.

Por qué así: Soma es un lenguaje para construir IAs, no un asistente. Lo propio de un
asistente (persona, herramientas, con quién habla) se escribe en Soma, en `lib/`; el
runtime da primitivas generales y las protecciones (decisión del 18 de diciembre de
2026, ver §31 de `SOMA_modelos_sinapsis_topologias.md`).

### 9.11 Auditoría y métricas

`vm_audit_event` añade filas a `audit_log` (sesiones, snapshots, scripts,
consolidaciones) y `vm_record_metric` a `metrics`. Son «best-effort»: si fallan (por
ejemplo, en una base de solo lectura), no detienen la operación auditada.

### 9.12 Las fechas de la base de datos

Todas las columnas de fecha que escribe la VM (`creado_en`, `ultimo_acceso`, `inicio`,
`fin`, `ts`, `aplicada_en`...) guardan la **fecha y hora reales en UTC**, en ISO 8601 con
milisegundos: `2026-12-17T15:04:05.123Z` (`vm.c: vm_now_text`). Se ordenan bien como
texto y SQLite las entiende: `date(creado_en, 'localtime')` da el día en hora local, que
es lo que hará falta para preguntas como «qué pasó ayer».

Hasta diciembre de 2026 se guardaba el tiempo simulado (`vm->time_ms`, p. ej.
`'500.000000'`), que vuelve a 0 en cada ejecución. Esas filas viejas no se pueden
convertir, porque la fecha real nunca se guardó: para consultas por fecha, quédate con
las que tienen formato de fecha (`creado_en LIKE '____-%'`).

### 9.13 Variables de entorno

| Variable | Efecto |
|---|---|
| `SOMA_EMBED_CMD` | comando del embedder externo (texto por stdin, 64 números por stdout) |
| `SOMA_SIMILAR_MIN` | coseno mínimo de `recuperar_similar` con embedder externo (por defecto 0.5) |
| `SOMA_VEC0_PATH` | ruta de la extensión vec0 (si no, `../extensions/vec0.so` junto al ejecutable o `extensions/vec0.so`) |
| `SOMA_LEXICO_DIR` | carpeta del léxico (si está puesta, solo esa) |
| `SOMA_AUTHOR` | autor de los scripts guardados |
| `SOMA_SIM_BIN` | binario del sandbox cuando el proceso no es `soma_sim` (por ejemplo, en los tests) |

---

## 10. Errores

Hay tres momentos en los que algo puede fallar, y cada uno informa a su manera.

**1. Al compilar el `.soma` (Python).** El parser lanza su propio `SyntaxError`
(`parser.py`, no el de Python) con la posición: `Sintaxis error l2:c13: se esperaba una
expresion, recibido )`. El compilador lanza `ValueError` para lo que la VM no admite.
`__main__.py` los captura y los escribe como `Error: ...` (sin volcado de Python), con
código de salida 1. Un error al final del fichero o una expresión con cientos de niveles
de anidamiento también dan un mensaje limpio (se arregló en las olas de listas y
funciones).

**2. Al ensamblar (C).** `vm_load_text` devuelve -1 ante un opcode desconocido, un
operando que falta o un texto mal cerrado, y `main.c` dice
`error: no se pudo ensamblar 'FICHERO'`, sin indicar la línea. Con código generado por el
compilador no debería ocurrir nunca; si ocurre, es un error del compilador.

**3. Al ejecutar (C).** Cualquier instrucción que falla llama a `vm.c: vm_fail(vm, msg)`,
que copia el mensaje en `vm->error` (máximo 127 caracteres) y devuelve -1; `vm_run`
devuelve -1 en cadena. Antes de ejecutar cada instrucción, `vm_run` copia su `line` y
`column` en `vm->error_line`/`error_column`, de modo que cuando algo falla, la VM sabe qué
instrucción era. `vm_error_position` lo expone y `main.c: cmd_vm_impl` escribe:

```
error VM l3:c13: division por cero          # con marca #@3:13
error VM: division por cero                 # ensamblador escrito a mano, sin marca
```

La posición es la de la **expresión** que generó la instrucción (por eso, en
`imprimir(10 / x)`, la columna apunta a la `/`).

**Mensajes y su tono.** Los mensajes de error están en español y, cuando se puede, dicen
qué hacer: `no se puede sumar un texto y un numero (convierte con texto(n) o numero(t))`,
`clave no encontrada en el diccionario (compruebala con contiene o usa obtener)`,
`calibrar: estimula antes sus entradas, para saber a que ritmo disparan`. Si añades uno,
mantén ese estilo. La tabla de la sección 14 de `docs/LENGUAJE.md` recoge los más
comunes.

**Qué pasa con el estado tras un error.** `vm_run` se detiene; `main.c` destruye la VM
(`vm_destroy` hace rollback de una transacción abierta y cierra la base de datos) y sale
con código 1. Lo que ya se escribió en la base fuera de una transacción, escrito queda.
Ver en la sección 13 el caso de las sesiones que quedan abiertas.

---

## 11. Cómo extender la VM sin romperla

### 11.1 Añadir un opcode

Lista de comprobación (CLAUDE.md, «Añadir un opcode»):

1. **`vm.h`**: añade el nombre al `enum VmOpcode` (mejor al final: el número no se
   guarda en ningún sitio, pero así no cambian los números que muestra la traza) y
   documenta su efecto sobre la pila en el comentario de arriba, con el mismo formato.
2. **`vm.c`, `vm_run`**: añade el `case`. Saca los operandos con `vm_pop` (números) o
   `vm_pop_value`/`vm_pop_text`, valida, y apila con `vm_push`/`vm_push_value`. Falla con
   `return vm_fail(vm, "mensaje claro")`. Termina con `break` (o `continue` si fijaste
   `pc`). Recuerda el orden: **lo último que se apiló es lo primero que se saca**.
3. **`vm.c`, tabla `VM_OPS`** al final del fichero: `{"NOMBRE", VM_NOMBRE}`. Si lleva
   operando, añádelo en la rama correspondiente de `vm_load_text` (lista de opcodes con
   número obligatorio, o con texto entre comillas). Si puede tomar su texto de la pila,
   añádelo a `vm_takes_stack_text`.
4. **Si se expone en el lenguaje**: en `parser.py`, la palabra clave
   (`BODY_KEYWORDS`/`RESERVED`) o la función (`FUNCTIONS`, con su número de argumentos);
   en `vm_codegen.py`, su emisión en `_emit_statement` o `_emit_expr_code`, cuidando que
   la sentencia deje la pila equilibrada (añade `POP` si el opcode deja un valor que no se
   usa). Si la vía C no lo soporta, que `codegen_c.py` lo rechace explícitamente.
5. **Tests**: uno en `tests/test_vm.c` con el ensamblador directo (casos normales y de
   error) y uno en `tests/test_frontend.py` con un `.soma`.
6. **Documentación**: `docs/LENGUAJE.md` (sus tablas de las secciones 9 y 12; la sección
   16 dice qué tocar) y, si cambia una decisión, `CLAUDE.md`.

### 11.2 Añadir una función nativa: el ejemplo de `parecido`

Casi todo lo que se añade al lenguaje como función es una nativa: no hace falta un opcode
nuevo. La última que se añadió, `parecido(a, b)` (número 42), tocó exactamente esto:

| Fichero | Cambio |
|---|---|
| `vm.h` | en el comentario de `NATIVE_CALL`: «42 parecido(a, b): relación de dos palabras según el léxico, 0..1: ver vm_native_similar» |
| `vm.c` | la función `vm_native_similar(vm, argc)` (y su ayudante `vm_is_diacritic_word`), y en `vm_run`, `case VM_NATIVE_CALL`, una rama `if (fn == 42) { ... }` |
| `parser.py` | `"parecido": (2, 2)` en `Parser.FUNCTIONS` (mínimo y máximo de argumentos) |
| `vm_codegen.py` | `"parecido": 42` en `_NATIVES` |
| `tests/test_frontend.py` | `test_parecido_relates_two_words`: valores esperados, la regla de las tildes diacríticas, un error de tipo y el rechazo del número de argumentos al compilar |
| `docs/LENGUAJE.md` | la tabla de funciones de la sección 9 y un párrafo en «Textos» |

Puntos a vigilar:

- **El reparto por rangos.** En `case VM_NATIVE_CALL`, `vm_run` desvía cada rango de
  números a su función (8–13 textos, 14–23 colecciones, 24–31 red, 32–37 crecimiento,
  38–41 aprendizaje estable, 42 `parecido`) y lo que no cae en ningún rango va al
  `switch` de 0–7, que da `funcion nativa desconocida`. Una nativa 43 necesita su propia
  rama.
- **Los argumentos se sacan al revés**: el último argumento está en el tope. Por eso
  `vm_native_similar` saca primero `b` y luego `a`.
- **Como mucho 8 argumentos** (`argc > 8` es error).
- **El número de argumentos se comprueba en los dos lados**: el parser al compilar y la
  VM al ejecutar (por si alguien escribe el ensamblador a mano).
- **Tipos**: usa `vm_pop_text` si exige texto; el error de tipo sale solo.
- Si la función crea textos o colecciones, apílalos con `vm_push_text`/`vm_push_value`,
  nunca con `vm_push`.

### 11.3 Añadir un array por neurona o por sinapsis

1. Declara el puntero en `struct Vm`.
2. Añádelo a `VM_NEURON_ARRAYS` o `VM_SYNAPSE_ARRAYS`. Con eso se reserva, crece (con
   los elementos nuevos a cero) y se libera solo.
3. **Inicialízalo en todos los sitios donde nace o se reutiliza un elemento**, porque un
   hueco reutilizado no vuelve a cero solo:
   - neuronas: `vm_reset_neuron_slot` (la llaman todos los `NEW_NEURON*`,
     `vm_create_neuron` y `vm_snapshot_load`);
   - sinapsis: cada `case VM_NEW_SYNAPSE*` de `vm_run`, `vm_connect` (que reutiliza
     huecos de desconectadas: mira cómo pone a cero `syn_elig` y `syn_rigid`),
     `vm_disconnect` si debe borrarse al desconectar, y `vm_snapshot_load`.
4. Si debe sobrevivir a `guardar`/`cargar`, añade su columna (11.4).
5. Si interviene en la dinámica de red declarada, piensa en la equivalencia con la vía C
   (8.11).

### 11.4 Añadir una columna a la base de datos

1. Añádela **al final** de la tabla en el `CREATE TABLE IF NOT EXISTS` de
   `vm_create_internal` (para bases nuevas).
2. Añade un `ALTER TABLE tabla ADD COLUMN ...` **al final** de la lista `migrations[]`
   (para bases antiguas), con el mismo tipo y valor por defecto.
3. **Cuidado con los `INSERT ... VALUES(?1, ?2, ...)` posicionales**: `vm_snapshot_save`
   inserta en `snapshot_neurons` (34 columnas) y `snapshot_synapses` (15) **sin nombrar
   las columnas**, confiando en su orden físico. En una base antigua, las columnas añadidas
   con `ALTER` quedan al final en el orden de la lista; por eso el orden del `CREATE` y el
   de los `ALTER` deben coincidir. Actualiza el número de `?N` y los `bind`.
4. Léela en la carga por nombre (`SELECT col1, col2... FROM ...`) y con un valor por
   defecto sensato para filas antiguas.
5. Si la columna necesita un índice, créalo **después** de las migraciones, no en el
   script del esquema (lección de `idx_recalls_session`, 9.2).
6. Si cambias la forma de una tabla más allá de añadir columnas, escribe una migración
   transaccional e idempotente como `vm_migrate_prototype_tables` (detecta la forma vieja
   con `PRAGMA table_xinfo`, construye una tabla `_new`, copia, borra y renombra), y un
   test que abra una base con la forma vieja (`test_vm_literal_migration`,
   `test_vm_prototype_tables_migration`).
7. Si usas una función de SQLite que `vm.c` no tenía, declara su prototipo arriba.

### 11.5 Llamar a un programa externo

El patrón ya existe con `SOMA_EMBED_CMD` (`vm_embed_external`). Para que un *programa*
Soma ejecute otro programa está la primitiva `proceso` (§9.10). Comprender y razonar no
se delegan a programas externos: se construyen con la red y el lenguaje. La voz, en cambio, se decidió
que vaya dentro del proceso (whisper.cpp y espeak-ng enlazados, ver §29 de
`SOMA_modelos_sinapsis_topologias.md`), sin comandos externos. En el patrón, el comando lo pone
el operador en una variable de entorno, la VM lo lanza con `fork` + `/bin/sh -c`, le
escribe por un tubo y lee la respuesta por otro, y si algo falla tiene un plan B. En los
tests se usan programas falsos para que `make test` no necesite modelos instalados
(`test_similar_recall_with_external_embedder`). Ten en cuenta dos límites del ejemplo
existente: escribe todo el texto antes de empezar a leer (si el programa externo escribe
más de 64 KB antes de leer su entrada, los dos se bloquean) y lee como mucho 8 KB de
respuesta.

### 11.6 Trampas conocidas

- **Recompila tras tocar C.** `soma vmrun` usa `build/soma_sim`; sin `make` pruebas el
  binario viejo. La copia que deja `make install` en `~/.local/bin` también se queda vieja.
- **Saltos absolutos**: no insertes instrucciones delante de saltos ya emitidos.
- **Pila equilibrada**: cada sentencia deja la pila como estaba.
- **`realloc` mueve los arrays**: no guardes punteros a elementos de neuronas o sinapsis.
- **Recolector**: los punteros a textos valen hasta la siguiente instrucción; no guardes
  un `VmText *` en un sitio que sobreviva a la instrucción.
- **`vm_push` frente a `vm_push_value`**: con `vm_push`, un texto se convierte en NaN.
- **vec0**: `rowid` con `bind_int64`; nada de `INSERT OR REPLACE`. Los dos fallan en
  silencio.
- **Cambiar el hashing** exige subir `VM_EMB_ALGO_VERSION`. **Cambiar el formato del
  léxico binario** exige cambiar a la vez `tools/build_lexico.py` y `lexicon.c`.
- **Equivalencia C↔VM**: toca `sim.c` y su espejo a la vez.
- **Rechaza, no ignores**: lo que la VM no soporta, `ValueError` explícito y un test.
- **Aprendizaje**: comprueba cualquier cambio de dinámica o aprendizaje con varias
  semillas y un control, nunca con una sola ejecución (sección 12).

---

## 12. Cómo comprobar que no has roto nada

### 12.1 La suite completa

```sh
make test       # tests C de neuronas, sinapsis y VM + CLI + frontend; menos de 1 minuto
```

Debe quedar **verde entero**. GitHub la ejecuta en cada subida (`.github/workflows/
tests.yml`), en dos variantes: normal y con sanitizers. `gh run list` muestra el
resultado.

Ejecutar solo una parte:

```sh
python3 tests/test_frontend.py TestVmCodegen.test_vmrun_variable_dt   # un test de Python
make build/test_vm && ./build/test_vm      # la suite C de la VM (no hay filtro por test)
bash tests/test_cli.sh                     # CLI; requiere build/soma_sim
```

### 12.2 ASan y UBSan

AddressSanitizer detecta accesos fuera de memoria, uso tras liberar y fugas;
UndefinedBehaviorSanitizer, comportamientos indefinidos de C (desbordes de enteros con
signo, desplazamientos inválidos...). Los objetivos del `Makefile` no dependen de
`CFLAGS`, así que hay que limpiar antes y después:

```sh
make clean && make test CFLAGS="-std=c11 -g -O1 -Wall -Wextra -Werror -fsanitize=address,undefined"
make clean && make
```

Hazlo siempre que toques memoria en C (arrays, textos, colecciones, `realloc`).

### 12.3 Benchmarks

```sh
make bench                                     # red y comparativas (vía C)
python3 benchmarks/bench_recovery_inprocess.py # p95 de recuperación de memoria
.venv/bin/python benchmarks/bench_neuron.py    # validación contra NEURON (necesita el venv)
N=6,10 DESDE=0 python3 benchmarks/bench_dialogo_aprende.py   # diálogo que aprende
```

### 12.4 Medir aprendizaje con varias semillas

Las cosas que aprenden son **sensibles**: un cambio pequeño en un parámetro puede subir
el acierto con una semilla y hundirlo con otra. Por eso, en este proyecto:

- **Nunca se concluye de una sola ejecución.** Se miden varias semillas y se dan la
  media y el mínimo (por ejemplo, «96 % con 6 frases, mínimo 83»).
- **Siempre con un control**: lo mismo sin la novedad (sin recompensa, sin crecer...).
  Si el control acierta igual, la novedad no sirve.
- **Semillas nuevas para el resultado**: las semillas con las que se ajustó un parámetro
  no valen para medirlo, porque el ajuste ya «se las sabe». Se ajusta con unas y se mide
  con otras.

Hay dos tipos de semilla: la del experimento (qué frases se enseñan y en qué orden; en
`bench_dialogo_aprende.py`, `DESDE`) y la del azar del programa (`semilla(n)` en el
`.soma`; si no se llama, la VM empieza siempre con la misma, 1).

---

## 13. Puntos delicados y rarezas conocidas

Lo que sigue está comprobado en el código o ejecutándolo. Algunas cosas son decisiones
aceptadas; otras, problemas pendientes. Conviene conocerlas antes de construir encima.

1. **Arreglado (diciembre de 2026): una sesión sin cerrar bloqueaba el cuerpo para
   siempre.** Ahora `vm_destroy` la aborta y `abrir_sesion` aborta las de procesos
   muertos de la misma máquina (9.9).
2. **Arreglado (diciembre de 2026): las fechas eran tiempo simulado.** Ahora son reales;
   las filas viejas conservan el formato anterior (9.12).
3. **Arreglado (diciembre de 2026): la memoria no se separaba por cuerpo** al recuperar.
   Ahora cada cuerpo solo ve sus recuerdos (9.6).
4. **Arreglado (diciembre de 2026): los números de sinapsis cambiaban al cargar** un
   snapshot. Ahora se guardan con su número (9.8).
5. **Arreglado (diciembre de 2026): una sinapsis básica y una química entre la misma
   pareja impedían guardar**: la clave de `snapshot_synapses` era `(brain, pre, post)`.
   Ahora es `(brain, syn_idx)` (9.8). Lo fijan `test_snapshot_keeps_synapse_numbers`
   (C) y los tests del mismo nombre y `test_old_snapshot_table_is_migrated` (frontend).
6. **Arreglado (diciembre de 2026): el sandbox confundía salida larga con tiempo
   agotado.** El padre dejaba de leer al llenar 64 KB; el hijo se bloqueaba al escribir
   (el tubo también se llena) y, al vencer el tiempo, se le mataba y se informaba
   `timeout` aunque el script fuera correcto. Ahora el padre sigue leyendo y descarta lo
   que no cabe (`vm_sandbox_read`); el script termina bien y su salida acaba, en la
   última línea completa que cabe, con el aviso `[salida recortada]`
   (`vm_sandbox_mark_truncated`). Lo fija un caso de `tests/test_cli.sh` que imprime
   20 000 líneas.
7. **Arreglado (diciembre de 2026): Hodgkin-Huxley perdía spikes con `dt` mayor que
   0.025 ms.** `hh_integrate_i` divide el paso en subpasos, pero solo se miraba el cruce
   de 0 mV en el último: con `dt` 0.1, 19 spikes en un segundo en vez de 69. Ahora marca
   `crossed` si cualquier subpaso cruza, y `hh_check_spike` lo consulta. Da 69–70 con
   cualquier `dt` (`test_hh_rest_and_spikes`); `example_hh.soma` pasa de 4 a 14 spikes
   en 200 ms por las dos vías, y una HH calibrada responde con 29 spikes en vez de 1.
8. **Unidades de HH con sinapsis.** La corriente sináptica se calcula en pA y a una HH se
   le suma tal cual a su corriente en µA/cm² (`vm_step_neuron`). Revisar si es
   intencionado.
9. **Arreglado (diciembre de 2026): trazas del triplet congeladas en sinapsis quietas.**
   El atajo de sinapsis quietas (8.3) se saltaba también el decaimiento de las trazas,
   pero un spike post pone `r_post` y `r_post2` a 1 aunque la sinapsis esté quieta. Esas
   trazas se quedaban en 1 y, cuando por fin llegaba un spike pre, el triplet deprimía
   como si el post acabara de disparar (un peso bajaba de 0.5 a 0.488 tras 1 s de
   silencio). Ahora una sinapsis solo cuenta como quieta si sus trazas ya están a 0, en
   la VM y en `sim.c`. Lo fija `test_vm_triplet_quiet_traces_decay` en `tests/test_vm.c`.
   Cambió ligeramente la actividad de las redes triplet (menos de un 1 % de spikes en
   las pruebas); pairwise y BCM salen idénticas.
10. **La cola de retardo química entrega varios spikes juntos** en el instante del
    primero (8.2).
11. **`SESSION_OPEN` no sube la versión** del cuerpo: la sube `TX_COMMIT`. (El comentario
    de `vm.h` y la tabla de `LENGUAJE.md` decían «versión+1»; ya están corregidos.)
12. **El ensamblador no dice qué línea falló** (sección 10).

---

## 14. Glosario

**AdEx.** Modelo de neurona «exponencial adaptativo»: como LIF, pero con un término
exponencial que hace el disparo más realista y una corriente de adaptación `w` que
crece con cada spike (la neurona se cansa).

**Backfill.** Rellenar después datos derivados que faltan en filas antiguas (vectores,
índices).

**BCM.** Regla de plasticidad (Bienenstock-Cooper-Munro) en la que el peso sube o baja
según si la actividad post está por encima o por debajo de un umbral que se desliza con
la propia actividad.

**Bytecode / ensamblador.** Lista de instrucciones simples para una máquina virtual. En
Soma es texto, una instrucción por línea.

**Coseno (similitud).** Medida de cuánto apuntan dos vectores en la misma dirección: 1
igual, 0 nada que ver.

**Cuerpo (brain, body).** En el lenguaje, las sentencias que se ejecutan. En la base de
datos, un nombre bajo el que se guardan un snapshot, sesiones y versión.

**Desnormal.** Número de coma flotante tan pequeño (< ~2.2·10⁻³⁰⁸) que el procesador lo
trata por una vía lenta. Ver `syn_flush`.

**Dopamina (factor).** Multiplicador del cambio STDP pairwise (`SET_DOPAMINE`).

**Embedding.** Vector de números que representa un texto.

**Engrama.** Un recuerdo guardado: texto, saliencia, tipo y metadatos (fila de
`engrams`).

**Equivalencia C↔VM.** Garantía de que la misma red da los mismos spikes por las dos vías.

**FTS5.** Módulo de SQLite para búsqueda de texto completo: un índice de palabras que
encuentra rápido qué filas las contienen.

**fts5vocab.** Tabla virtual de SQLite que lista las palabras que hay en un índice FTS5.

**Hodgkin-Huxley (HH).** Modelo biofísico de neurona con canales de sodio y potasio; el
más detallado y caro de los cinco.

**Homeostasis.** Mecanismo que mantiene la actividad de una neurona cerca de un objetivo
moviendo su umbral.

**Idempotente.** Que hacerlo dos veces da lo mismo que una (las migraciones).

**Izhikevich.** Modelo de neurona de dos variables, barato y capaz de muchos patrones de
disparo según sus parámetros `a, b, c, d`.

**Lema.** Forma de diccionario de una palabra («llamar» para «llamo», «llamas»).

**LIF.** *Leaky integrate-and-fire*: el modelo más simple. El voltaje integra la
corriente, se fuga hacia el reposo y, al pasar el umbral, dispara y se reinicia.

**Marcar y barrer.** Recolector de basura que marca lo alcanzable desde las raíces y
libera el resto.

**Máquina de pila.** Máquina virtual cuyas instrucciones toman sus datos de una pila y
dejan ahí el resultado.

**Multi2.** Neurona de dos compartimentos (soma y dendrita) acoplados.

**NaN-boxing.** Guardar otros tipos de valor (aquí, referencias a textos y colecciones)
dentro de los patrones de bits NaN de un `double`.

**NMDA.** Tipo de sinapsis excitadora lenta cuyo canal está bloqueado por magnesio
cuando la neurona está en reposo.

**Plasticidad.** Capacidad de una sinapsis de cambiar su peso; en Soma también el número
0..1 que dice cuánto puede cambiar (1 − rigidez).

**R-STDP.** STDP modulado por recompensa: los pares de spikes dejan una traza y la
recompensa decide si el peso sube o baja.

**Rigidez.** 1 − plasticidad. Con 1, la sinapsis no aprende.

**Saliencia.** Importancia de un engrama (0..1 en la práctica).

**Sandbox.** Entorno aislado y limitado donde se ejecuta código no fiable.

**Sesión.** Registro de que un proceso trabaja con un cuerpo, para detectar escrituras
concurrentes.

**Sinapsis.** Conexión de una neurona (pre) a otra (post).

**Snapshot.** Foto de la red (neuronas y sinapsis) guardada en la base de datos.

**Spike.** Disparo de una neurona: un evento instantáneo.

**STDP.** *Spike-timing-dependent plasticity*: el peso sube si `pre` dispara justo antes
que `post` y baja si dispara justo después.

**Traza de elegibilidad.** Memoria que decae, por sinapsis, de cuánto contribuyó
recientemente a la actividad; la recompensa la convierte en cambio de peso.

**Triplet STDP.** Variante del STDP que tiene en cuenta tríos de spikes, de modo que las
ráfagas potencian más.

**vec0 (sqlite-vec).** Extensión de SQLite para guardar vectores y buscar los más
cercanos.

**Xorshift64\*.** Generador de números pseudoaleatorios rápido y determinista: la misma
semilla da siempre la misma serie. Lo usan `sim.c`, su espejo en Python y la VM.

**X-macro.** Técnica de C: una macro con la lista de elementos que otra macro expande
para hacer lo mismo con cada uno.

---

## 15. Mapa rápido de funciones

| Quiero entender... | Mira |
|---|---|
| el bucle del intérprete | `vm.c: vm_run` |
| el ensamblador | `vm.c: vm_load_text`, `VM_OPS`, `vm_unescape` |
| los valores, textos y colecciones | `vm.c: vm_tagged`, `vm_push`, `vm_pop*`, `vm_new_text_owned`, `vm_new_collection` |
| el recolector | `vm.c: vm_collect`, `vm_mark_values` |
| comparar y concatenar | `vm.c: vm_compare`, `vm_equal`, `vm_concat`, `vm_concat_lists` |
| un paso de la red | `vm.c: vm_do_tick`, `vm_step_neuron` |
| las ecuaciones | `neuron.c`, `synapse.c` |
| conectar y crecer | `vm.c: vm_connect`, `vm_disconnect`, `vm_create_neuron`, `vm_sprout` |
| recompensa | `vm.c: vm_reward`, `vm_native_network` |
| aprender sin olvidar | `vm.c: vm_calibrate`, `vm_probe`, `vm_learn_case`, `vm_find_detector` |
| abrir y migrar la base | `vm.c: vm_create_internal`, `vm_migrate_*` |
| guardar y buscar recuerdos | `vm.c: vm_mem_store`, `vm_store_vector`, `vm_embed_text`, `vm_find_literal`, `vm_mem_recall_hybrid`, `vm_mem_recall_similar` |
| palabras relacionadas | `lexicon.c: lex_normalize`, `lex_query_new`, `lex_query_match` |
| snapshots | `vm.c: vm_snapshot_save`, `vm_snapshot_load`, `vm_snapshot_register` |
| sesiones | `vm.c: vm_session_open`, `vm_session_close`, `case VM_TX_COMMIT` |
| scripts | `vm.c: vm_script_save_ex`, `vm_sandbox_run`; `main.c: cmd_vm_sandbox_child` |
| la traducción `.soma` → ensamblador | `vm_codegen.py: soma_vm_text`, `_emit_body`, `_emit_statement`, `_emit_expr_code`, `_finish` |
| el espejo de la red de `sim.c` | `vm_codegen.py: _Rng`, `_generate_edges`, `_is_inhibitory` |
| un programa grande que lo usa todo | `examples/vm_dialogo_aprende_demo.soma` |

Ese último ejemplo es un buen ejercicio final: un diálogo en el que cada palabra enciende
una neurona creada con `crear_neurona`, las respuestas son otras neuronas conectadas con
`conectar` y `fijar_peso`, aprende con `aprender_con_recompensa`, `recompensar` y
`aprender_caso`, relaciona palabras nuevas con conocidas mediante `parecido`, y al
despedirse guarda la red con `guardar` y sus nombres en un engrama con `recordar`, para
recuperarlos al día siguiente con `cargar` y `recuperar_texto`. Léelo con este documento
al lado: verás cada pieza de la VM trabajando.
