# Apunte completo de CyPLP

## Clase 1: Evaluación de lenguajes y sintaxis

Un lenguaje se juzga por cómo afecta la producción de software. Para comparar lenguajes se usan criterios, y la sintaxis es la primera capa: define cómo se escribe un programa válido.

### Criterios para evaluar un lenguaje

| Criterio | Qué significa |
| --- | --- |
| Simplicidad y legibilidad | Programas fáciles de escribir, leer, aprender y enseñar. Atentan contra esto: demasiados componentes, un mismo concepto con distintas sintaxis, una misma notación para conceptos distintos, abuso de operadores sobrecargados. |
| Claridad en las ligaduras | Los elementos se ligan a sus atributos en distintos momentos (definición, implementación, escritura, compilación, carga, ejecución); esa ligadura debe ser clara. |
| Confiabilidad | Seguridad: chequeo de tipos (cuanto antes se detecta un error, más barato es arreglarlo) y manejo de excepciones. |
| Soporte | Compilador o intérprete accesible, varias plataformas, tutoriales y cursos. |
| Abstracción | Usar estructuras complejas ignorando sus detalles: abstracción de procesos y de datos. |
| Ortogonalidad | Pocas primitivas que se pueden combinar libremente, y toda combinación es legal y tiene sentido. Ej.: en Ruby todo es una expresión y casi todo es un objeto. |
| Eficiencia | En tiempo, espacio y esfuerzo humano; posibilidad de optimizar. |

### Sintaxis y semántica

- **Sintaxis**: reglas que dicen cómo combinar letras, dígitos y símbolos para formar programas. Responde *¿está bien escrito?*
- **Semántica**: reglas que dan significado a los programas sintácticamente válidos. Responde *¿qué hace?*

Ejemplo: `v: array [1..10] of integer;` (Pascal) e `int v[10];` (C) tienen sintaxis distinta y la misma semántica.

**Características que debe tener una buena sintaxis**: legibilidad, verificabilidad, facilidad de traducción y falta de ambigüedad.

### Elementos de la sintaxis

- **Alfabeto**: el conjunto de caracteres (importa, por ejemplo, para el orden al comparar; Python 2 vs. 3 y UTF-8).
- **Identificadores**: en general, letras y dígitos empezando con letra. Limitar la longitud resta legibilidad.
- **Operadores**: `+` y `-` son casi universales; el resto varía (`**` o `^` para la potencia).
- **Comentarios y blancos**: hacen el código más legible (“el código se lee muchas más veces de lo que se escribe”).
- **Palabras clave y reservadas**: una *palabra clave* tiene significado en un contexto; una *reservada* además no puede usarse como identificador. Ayudan a la legibilidad y a traducir más rápido. Si no se reservan, hay que distinguirlas por contexto (en PL/1 es válido `if if=1 then if=0;`).

### Estructura sintáctica

- **Words (vocabulario)**: identificadores, operadores, palabras clave. Se forman a partir del alfabeto.
- **Expresiones**: a partir de datos devuelven un resultado.
- **Sentencias**: el componente más importante; pueden ser simples, estructuradas o anidadas.

Dos niveles de reglas:

- **Reglas léxicas**: cómo formar las words a partir de los caracteres. Ej.: si se distinguen mayúsculas, si “distinto” es `!=` (C) o `<>` (Pascal).
- **Reglas sintácticas**: cómo combinar las words en expresiones y sentencias. Ej.: el `if` de C no lleva `then` y el de Pascal sí.

### Tipos de sintaxis

- **Abstracta**: la **estructura** (qué partes tiene la construcción).
- **Concreta**: la parte **léxica** (con qué símbolos se escribe).
- **Pragmática**: el **uso práctico** (qué es más legible o más propenso a errores).

```
while (x != y) { ... }          // C
while x <> y do begin ... end   { Pascal }
```

Misma sintaxis abstracta (*while condición bloque*), distinta concreta (`!=`/`<>`, `{}`/`begin end`). Pragmática: `<>` es más legible, y omitir las llaves cuando hay una sola sentencia lleva a errores al agregar otra.

### Cómo se define la sintaxis

Hace falta una descripción **finita** para un conjunto **infinito** (todos los programas válidos). Tres formas: lenguaje natural (Fortran), **BNF** (Algol) y **diagramas sintácticos**.

**Gramática**: una 4-tupla `G = (N, T, S, P)`: no terminales, terminales, símbolo inicial (distinguido) y producciones.

**BNF (Backus-Naur Form)**: un *metalenguaje* con metasímbolos `< >` (no terminal), `::=` (se define como) y `|` (o).

```
<digito>  ::= 0|1|2|3|4|5|6|7|8|9
<natural> ::= <digito> | <digito> <natural>     ← producción recursiva
```

- Las **producciones recursivas** hacen que el lenguaje sea infinito. Recursión a la izquierda → asociatividad a izquierda; a la derecha → asociatividad a derecha.
- **Gramática ambigua**: una misma sentencia tiene **más de un árbol de derivación**. Ej.: `<exp> ::= <exp>+<exp> | <exp>*<exp> | <id>` permite leer `A+B*C` como `(A+B)*C` o `A+(B*C)`.
- **Subgramáticas**: una gramática se arma con otras (la de expresiones usa la de números y la de identificadores). Así trabajan los compiladores.
- **Libre de contexto**: BNF y EBNF no miran el contexto, por eso aceptan `int e; a := b + c;` aunque `a` no esté declarada o los tipos no coincidan. Eso lo resuelve la semántica estática (clase 2).

**EBNF (BNF extendida)**: mismo poder expresivo, pero más corta porque reemplaza la recursión por metasímbolos: `[ ]` opcional, `( | )` elegir una alternativa, `{ }` repetición (`*` cero o más, `+` una o más).

```
BNF:   <enterosig> ::= + <entero> | - <entero> | <entero>
       <entero>    ::= <digito> | <entero> <digito>
EBNF:  <enterosig> ::= [ (+|-) ] <digito> { <digito> }*
```

**Diagramas sintácticos (Conway)**: un grafo por cada regla, con una entrada y una salida; una sentencia es válida si hay un camino que la describe. Equivalen a BNF pero se entienden mejor.

### Árboles y parsing

El **parsing** decide si un string pertenece al lenguaje y construye el **árbol sintáctico (de derivación)**. Puede ser top-down o bottom-up, de izquierda a derecha o al revés. Los compiladores usan bottom-up de izquierda a derecha.

```
<oración> ⇒ <sujeto><predicado> ⇒ Juan <verbo><objeto> ⇒ Juan compra un perro
```

> **Lo que se toma en el final:** características de la sintaxis; sintaxis abstracta, concreta y pragmática; BNF vs. EBNF; libre de contexto; reglas léxicas; gramáticas ambiguas (agosto 2026).

## Clase 2: Semántica y procesamiento de un lenguaje

La semántica da significado a un programa que ya está bien escrito. Se divide en estática (se controla antes de ejecutar) y dinámica (el efecto de ejecutar). Después se ve cómo un programa de alto nivel llega a ejecutarse: interpretación o compilación.

### Por qué no alcanza con la sintaxis

BNF y EBNF son libres de contexto: no pueden detectar una variable usada sin declarar, declarada dos veces o una asignación entre tipos incompatibles. Además, un mismo código puede significar cosas distintas en dos lenguajes. Ejemplo: en C una variable global se puede leer y modificar desde una función; en Python, si una función le asigna un valor, pasa a ser **local** (hay que declararla `global` para usar la de afuera).

### Semántica estática

- Se chequea **en compilación**, antes de ejecutar. Está entre la sintaxis y la semántica dinámica, más cerca de la sintaxis.
- No describe qué hace el programa sino cuáles son las **formas válidas** según el contexto: tipos compatibles, variables declaradas, sin duplicados.
- Se describe con **gramáticas de atributos** (Knuth, 1968): gramáticas **sensibles al contexto** que usan los compiladores.

**Gramática de atributos**: a cada símbolo de la gramática se le asocian **atributos** (tipo, valor, lugar en memoria, dígitos significativos) y a cada producción, **ecuaciones o reglas semánticas** que calculan esos atributos. Se escribe como una tabla:

| Regla gramatical | Regla semántica |
| --- | --- |
| `decl → tipo lista-var` | `lista-var.at = tipo.at` |
| `tipo → int` | `tipo.at = int` |
| `tipo → float` | `tipo.at = float` |
| `lista-var → id` | `id.at = lista-var.at`; `Añadetipo(id.entrada, lista-var.at)` |
| `lista-var1 → id , lista-var2` | `id.at = lista-var1.at`; `Añadetipo(...)`; `lista-var2.at = lista-var1.at` |

Para `float z, t` se arma un **árbol sintáctico atribuido**: `float` baja el atributo `at = float` a `z` y a `t`, y ambos se cargan en la tabla de símbolos. Al ejecutar las ecuaciones se llenan las tablas, se detectan duplicados y errores de tipo, y se genera código para el paso siguiente. Si hay errores, el programa no se ejecuta.

### Semántica dinámica

Describe el **efecto de ejecutar** cada construcción. Sus errores aparecen durante la ejecución: con `int notas[10];`, acceder a `notas[15]` es sintáctica y estáticamente correcto, pero falla al ejecutar. Un programa solo se ejecuta si es correcto en sintaxis y en semántica estática.

No hay una herramienta estándar como BNF para describirla. Se usan tres enfoques:

| Enfoque | Tipo | Cómo describe el significado | Ejemplo |
| --- | --- | --- | --- |
| Axiomática | Formal | El programa es una máquina de estados; cada sentencia se rodea de **predicados**: precondición y poscondición. Sirve para probar que un programa es correcto. | `{b ≠ 0} c := a / b {a = b*c + r y r < b}` |
| Denotacional | Formal | Asocia a cada construcción una **función matemática** (recursiva). | `F(<N>0) = 2·F(<N>)`, `F(<N>1) = 2·F(<N>) + 1`; para `110` da 6 |
| Operacional | No formal | Traduce cada construcción a un lenguaje de **bajo nivel sobre una máquina abstracta**; los cambios de estado de esa máquina son el significado. Es la más usada en los libros (PL/1 fue el primero). | Un `for` traducido a `i := pri; lazo: if i > ul goto sal; ...; i := i+1; goto lazo` |

Diferencia clave entre axiomática y denotacional: una describe los estados con **predicados**, la otra con **funciones**.

### Interpretación y compilación

La computadora solo entiende lenguaje de máquina. Primero se programaba en binario, después en **ensamblador** (códigos mnemotécnicos), que dependía de cada procesador. Los **lenguajes de alto nivel** independizaron el código de la máquina, pero necesitan un traductor. Esa elección la hace quien diseña el lenguaje, no el programador.

- **Intérprete** (Lisp, Smalltalk, Basic, Python, Ruby, PHP, Perl): traduce **durante la ejecución**, sentencia por sentencia: obtiene la próxima sentencia, determina la acción y la ejecuta.
- **Compilador** (Ada, C++, Fortran, Pascal): traduce **todo el programa antes** de ejecutarlo y genera un programa objeto que se puede reusar.

| Aspecto | Intérprete | Compilador |
| --- | --- | --- |
| Orden | Orden lógico de ejecución (no pasa necesariamente por todo) | Orden físico (recorre todo el código) |
| Tiempo | Decodifica cada vez: en un bucle, repite la traducción | Traduce una sola vez |
| Eficiencia | Más lento; hay que tener el intérprete instalado y el fuente es público | Más rápido al ejecutar; el fuente no se distribuye |
| Espacio | Menos: tablas y variables se crean cuando se usan | Más: una sentencia genera muchas de máquina, y todo se genera se use o no |
| Errores | Fácil ubicarlos: se relaciona la sentencia fuente con la que falla | Se pierde la relación fuente-objeto; mensajes pobres |

**Combinaciones:**

1. **Interpretar y después compilar**: se interpreta durante el desarrollo (errores más claros) y se compila la versión final (más eficiente).
2. **Compilar a código intermedio e interpretarlo**: genera código **portable**. Ej.: Java compila a *bytecodes* que interpreta la máquina virtual; también C#, VB.NET y Python.

### Etapas de un compilador

1. **Análisis** (ligado al código fuente):
   1. **Léxico (scanner)**: la etapa más larga. Divide el programa en *tokens* (identificadores, números, palabras clave, operadores), descarta comentarios y blancos, carga identificadores en la tabla de símbolos y da error si algo no es una categoría léxica válida.
   2. **Sintáctico (parser)**: a nivel de sentencia; construye el árbol sintáctico con la gramática y verifica la estructura.
   3. **Semántico (semántica estática)**: chequeo de tipos con gramáticas de atributos, duplicados, variables declaradas. Es el nexo entre análisis y síntesis.
   4. **Generación de código intermedio**: independiente de la máquina; lo más común es el **código de 3 direcciones** (`x := y op z`, con saltos y condicionales simples).
2. **Síntesis** (ligada a la máquina destino):
   1. **Optimización** (opcional): eliminar saltos dobles, código muerto o funciones no usadas, elegir entre velocidad y tamaño.
   2. **Generación de código objeto**.
   3. **Linkeditor**: une los módulos compilados por separado (librerías, unidades).
   4. **Loader**: carga el programa en memoria.

> **Lo que se toma en el final:** formas de definir la semántica; estática vs. dinámica con ejemplos de error; diferencia entre BNF y gramática de atributos.

## Clase 3: Entidades, ligaduras y variables

Un programa trabaja con **entidades** (variables, rutinas, sentencias) que tienen **atributos** (nombre, tipo, lugar en memoria...). Antes de usar una entidad, sus atributos tienen que tener valor: eso es la **ligadura**. Los lenguajes se diferencian en cuándo hacen cada ligadura y si después puede cambiar.

### Entidades, atributos y descriptor

| Entidad | Atributos |
| --- | --- |
| Variable | nombre, tipo, área de memoria, valor |
| Rutina | nombre, parámetros formales y reales, forma de pasaje |
| Sentencia | acción asociada |

El **descriptor** es el lugar donde se guardan los atributos de una entidad.

### Ligadura (binding)

**Ligadura**: la asociación entre una entidad y un atributo. Los lenguajes difieren en la cantidad de entidades, la cantidad de atributos, el **momento** de la ligadura y su **estabilidad** (si se puede modificar).

| Momento | Ejemplo en C | Tipo |
| --- | --- | --- |
| Definición del lenguaje | La palabra `int` nombra a los enteros; la forma de las sentencias | Estática |
| Implementación | Cómo se representa un `int` y sus operaciones | Estática |
| Compilación | En `int a;` se liga el tipo a la variable | Estática |
| Ejecución | El valor de `a` y su lugar en memoria | Dinámica |

- **Estática**: se establece **antes** de ejecutar y **no puede cambiar**.
- **Dinámica**: se establece **durante** la ejecución y **puede cambiar** según reglas del lenguaje.
- **Excepción: las constantes**. En Ada una constante puede ligarse en ejecución, pero después no cambia.

### La variable

Una variable es una **abstracción de una celda de memoria** (arquitectura Von Neumann): tiene un nombre, una dirección y la asignación modifica su valor en forma destructiva. Sus cinco atributos:

> **⟨nombre, alcance, tipo, l-valor, r-valor⟩**

#### Nombre

El identificador que se usa para referenciarla. Decisiones de diseño: longitud máxima (Fortran 6; C suele tomar 32; Python, Pascal, Java y Ada sin límite práctico), caracteres permitidos (`_`; en Ruby `$` para globales), si distingue mayúsculas (C y Python sí, Pascal no) y palabras reservadas.

#### Alcance

El rango de instrucciones donde el nombre es **conocido** (visibilidad).

- **Alcance estático (léxico)**: se determina mirando el **texto** del programa, sin ejecutarlo. Lo usan casi todos los lenguajes (C, Pascal, Ada, Python). El nombre se ve desde su declaración hacia los bloques anidados, salvo que otra declaración lo tape.
- **Alcance dinámico**: se determina por la **ejecución**: cada declaración vale para todo lo que se ejecute después, hasta que aparezca otra con el mismo nombre. Lo usan APL, Lisp original, Perl, Tcl. Es más fácil de implementar pero el código es más difícil de leer.

```c
int x;              // x externa
{ int x; ... }      // bloque A
{ int x; ... }      // bloque B
{ x = ...; }        // bloque C usa x
```

Con alcance **estático**, C siempre usa la `x` externa. Con alcance **dinámico**, si se ejecutó A y después C, usa la `x` de A; si se ejecutó B y después C, la de B.

Conceptos asociados:

- **Local**: declarada en la unidad.
- **No local**: usada en la unidad pero declarada en otra.
- **Global**: declarada en el programa principal.
- En Python, asignar dentro de una función crea una local; para usar la de afuera se declara `global` o `nonlocal`.
- **Espacio de nombres**: zona con nombre propio donde se declaran identificadores, para evitar choques de nombres en proyectos grandes o con librerías.

#### Tipo

El **conjunto de valores** que puede tomar y las **operaciones** permitidas. Protege a la variable de operaciones indebidas (chequeo de tipos). Puede ser **predefinido** (boolean, integer), **definido por el usuario** (con constructores: `type t = array[1..10] of integer`) o un **TAD** (el programador define la representación y las operaciones).

Momento de ligadura del tipo:

- **Estático** (en compilación, no cambia; chequeo estático). Fortran, Pascal, Ada, C, Java. Puede ser:
  - **Explícito**: por declaración (`int x;`).
  - **Implícito**: por reglas (Fortran: las que empiezan con I a N son enteras, el resto reales).
  - **Inferido**: se deduce de la expresión (lenguajes funcionales: `doble x = 2 * x` tiene tipo `num → num`).
- **Dinámico** (en ejecución, puede cambiar). APL, JavaScript, Python, Ruby. Más flexible (programación genérica) pero más costoso (descriptores, chequeo en ejecución) y menos legible.

#### L-valor y tiempo de vida

El **l-valor** es el área de memoria ligada a la variable. El **tiempo de vida** es el período en que existe esa ligadura. La **alocación** es el momento en que se reserva la memoria.

| Clase | Cuándo se aloca | Cuánto vive | Ejemplo |
| --- | --- | --- | --- |
| Estática | Antes de ejecutar | Todo el programa; es **sensible a la historia** (conserva su valor entre llamadas) | `static int c;` en C, globales |
| Automática | Al activar la unidad donde se declara | Hasta que la unidad termina | Variables locales de una función |
| Dinámica explícita | Cuando el programa la pide con un constructor (`new`, `malloc`) | Hasta que se libera (`free`, `dispose` o recolector de basura) | Nodos de una lista |
| Persistente | Existe en el ambiente, fuera de la ejecución | No depende del programa | Archivos, bases de datos |

Ejemplos de la clase: si P se llama varias veces, cada llamada aloca de nuevo `cont`; dos rutinas con una variable `sum` tienen dos alocaciones distintas; si P es recursivo, hay una `x` por cada activación.

#### R-valor

El **valor** guardado en el l-valor, interpretado según el tipo. En `x := x + 1`, la `x` de la izquierda usa su l-valor (dónde guardar) y la de la derecha su r-valor (qué vale). En `b := a` se copia el r-valor de `a` en el l-valor de `b`.

- La ligadura del r-valor es **dinámica por naturaleza**.
- **Constantes**: el valor se congela. Pascal: estática (`const pi = 3.1416`). Ada: dinámica pero estable.
- **Inicialización**: ignorarla (queda lo que había en memoria), valor por defecto (enteros en 0) o en la declaración (`int i = 0;` en C, `I, J : INTEGER := 0;` en Ada).

### Variables anónimas y punteros

Algunos lenguajes permiten que el r-valor de una variable sea una **referencia al l-valor de otra**. Con `new(pxi)` se aloca una **variable anónima** (sin nombre) y el puntero `pxi` queda apuntando a ella. También puede haber punteros a punteros.

### Alias y sobrecarga

- **Alias**: **varios nombres, una entidad**. Dos variables son alias si comparten el mismo objeto en el mismo ambiente; modificarlo por un camino lo modifica para todos. Hacen el código difícil de leer y causan errores.

```c
int x = 0;
int *i = &x;
int *j = &x;
*i = 10;        // ahora x y *j también valen 10
```

- **Sobrecarga**: **un nombre, varias entidades**. Es válida si hay información suficiente para elegir una sin ambigüedad. Ej.: `+` suma enteros en `i = j + k` y reales en `a = b + c`; los tipos desambiguan en compilación.

> **Lo que se toma en el final:** atributos de la variable; clasificación por tiempo de vida; estática vs. global vs. constante; punteros y sus problemas; alias; ligadura estática y dinámica. Es el tema más preguntado en los finales 2014-2016.

## Clases 4 y 5: Unidades, procesador abstracto y esquemas de ejecución

Un programa se divide en **unidades** (rutinas). Para entender qué pasa en memoria al ejecutarlas se usa una máquina imaginaria, **SIMPLESEM**. Según cuánto se sabe de la memoria antes de ejecutar, hay tres esquemas: **estático**, **basado en pila** y **dinámico**. Es el tema que más se tomó en 2026.

### Unidades (rutinas)

Una unidad es una **acción abstracta**: procedimientos (no devuelven valor) y funciones (devuelven un valor). C, C++ y Python solo tienen funciones y simulan procedimientos con funciones que devuelven `void`. Una rutina también tiene los cinco atributos:

- **Nombre**: se introduce en la declaración y se usa para invocarla. La llamada tiene que estar dentro del alcance del nombre.
- **Alcance**: desde la declaración hasta el cierre. En C, una función solo puede llamar a las declaradas **antes**.
- **Declaración vs. definición**: la declaración es el encabezado (prototipo); la definición incluye el cuerpo. Separarlas permite **rutinas mutuamente recursivas** (`int A(int, int);` antes de definir B, que llama a A). Pascal usa `forward`. Algunos compiladores de C, si no ven el prototipo, suponen que devuelve `int` (C++ no).
- **Tipo (signatura)**: `fun: T1 × T2 × ... × Tn → R`. Ej.: `sum: entero → entero`. Una llamada es correcta si los tipos de los reales coinciden con los formales.
- **L-valor**: dónde está guardado el cuerpo. **R-valor**: la ejecución de su código. Normalmente es estático; es dinámico con **punteros a rutinas** (variables de tipo rutina).

**Ligadura de parámetros reales y formales**:

- **Posicional**: el i-ésimo real con el i-ésimo formal. Puede combinarse con valores por defecto (C++: `distancia(10)` equivale a `distancia(10, 0)`).
- **Por nombre**: `Ejem(C => Z, A => X)` en Ada. Hay que conocer los nombres de los formales.

### Representación en ejecución

Cada invocación crea una **instancia de la unidad**, formada por:

- **Segmento de código**: las instrucciones; contenido **fijo**; va en la memoria de código.
- **Registro de activación (RA)**: los datos locales; contenido **cambiante**; va en la memoria de datos.

Otros elementos:

- **Punto de retorno**: dónde seguir al terminar la rutina; se guarda en el RA de la rutina llamada.
- **Ambiente de referencia**: **local** (variables en su propio RA) y **no local** (variables en el RA de otras unidades).

### El procesador abstracto SIMPLESEM

Sirve para **describir la semántica operacional**: cada construcción se traduce a instrucciones de esta máquina y su efecto en memoria es el significado. Permite entender la ejecución sin depender del hardware real.

- **Memoria de código C**: `C[y]` es la instrucción de la celda y.
- **Memoria de datos D**: `D[y]` es el valor de la celda y (y es el l-valor, `D[y]` el r-valor).
- **ip**: puntero a la próxima instrucción. Ciclo: tomar `C[ip]`, incrementar ip, ejecutar.

| Instrucción | Qué hace | Ejemplo |
| --- | --- | --- |
| `set destino, fuente` | Copia un valor en la memoria de datos | `set 10, D[20]`; `set 15, read`; `set write, D[50]`; `set 99, D[15]+D[33]*D[4]` |
| `jump dir` | Salto incondicional | `jump 47` |
| `jumpt dir, cond` | Salta si la condición es verdadera | `jumpt 47, D[13] > D[8]` |

También admite direccionamiento indirecto: `set D[10], D[20]` y `jump D[30]`.

### Los tres esquemas de ejecución

|  | Estático | Basado en pila | Dinámico |
| --- | --- | --- | --- |
| Memoria | **Fija**: se deduce del código | **Predecible**: no se conoce al compilar, pero sigue disciplina LIFO | **Impredecible** |
| Cuándo se aloca | Todo antes de ejecutar | Al activar cada unidad; se libera al terminar | En cualquier momento |
| Dónde | Zona fija | Pila | **Heap** |
| Recursión | No | Sí | Sí |
| Variables locales | Estáticas: sensibles a la historia | Automáticas: nuevas en cada activación | Dinámicas |
| Lenguajes | Fortran, Cobol | Algol 60, Pascal, C | Lisp, APL, Python |

La pila no es parte de la semántica del lenguaje: es parte del **modelo** que usamos para describirla.

### Esquema estático: C1, C2 y C2'

La cátedra construye lenguajes cada vez más complejos (C1, C2, ...) para ver qué necesita cada uno.

**C1**: un solo `main`, sentencias y tipos simples, sin funciones, datos de tamaño fijo. Hay un único RA con una celda por variable.

```
main() {                    0: set 0, read
  int i, j;                 1: set 1, read
  get(i, j);                2: jumpt 8, D[0] = D[1]
  while (i != j)            3: jumpt 6, D[0] <= D[1]
    if (i > j) i -= j;      4: set 0, D[0] - D[1]
    else j -= i;            5: jump 2
  print(i);                 6: set 1, D[1] - D[0]
}                           7: jump 2
                            8: set write, D[0]
                            9: halt
```

**C2 = C1 + rutinas internas**: datos globales, rutinas y `main`. Las rutinas son **disjuntas** (no anidadas) y **no recursivas**. Todo sigue siendo estático: un RA global y un RA fijo por rutina, en direcciones conocidas al compilar.

- Al llamar a una rutina se guarda el **punto de retorno** en su RA (`set 3, 125` guarda la dirección de vuelta) y se salta a su código. Al terminar se hace `jump D[3]`.
- Como cada rutina tiene **un único RA**, si se llamara a sí misma pisaría su punto de retorno y sus locales: por eso **no hay recursión**. Y como ese RA nunca se libera, las locales **conservan su valor** entre llamadas: son **sensibles a la historia**.

**C2' = C2 con compilación separada**: cada archivo se compila solo (`extern int k;`), con direcciones **relativas**. El **linkeditor** combina los módulos y completa las direcciones. Semánticamente C2 y C2' son iguales.

### Esquema basado en pila: C3 y C4

**C3 = C2 + recursión y valor de retorno.** Las rutinas pueden llamarse a sí mismas (recursión directa) o a través de otra (indirecta), y pueden devolver valores (funciones).

- El RA de cada unidad tiene **tamaño fijo y conocido**, pero no se sabe **cuántas instancias** habrá.
- El compilador liga cada variable con su **desplazamiento** dentro del RA: el desplazamiento es **estático**.
- La dirección donde se carga el RA es **dinámica**: la ligadura con direcciones absolutas solo puede hacerse **en ejecución**.
- Cada invocación **aloca un RA nuevo** y liga el segmento de código con ese RA. Al terminar, el RA se libera y el espacio queda para otros.

**Datos nuevos que hacen falta:**

- **Valor de retorno**: como el RA de la función se desaloca al terminar, el valor devuelto se guarda en el RA para que el llamador lo recupere.
- **Link dinámico**: puntero a la base del RA de la rutina **llamadora**.
- **current**: dirección base del RA de la unidad en ejecución (celda `D[0]`).
- **free**: próxima dirección libre en la pila (celda `D[1]`).
- **Cadena dinámica**: la cadena de links dinámicos de los RA activos; representa la secuencia de unidades activadas.

Molde del RA en C3: `valor de retorno | punto de retorno | link dinámico | variables locales`.

**Semántica del call y del return en SIMPLESEM:**

```
— call —
set 1, D[1] + 1          aloca lugar para el valor de retorno
set D[1], ip + 4         guarda el punto de retorno
set D[1] + 1, D[0]       guarda el link dinámico (el current actual)
set 0, D[1]              actualiza current
set 1, D[1] + size       actualiza free (reserva el RA)
jump comienzo            salta al código de la rutina

— return —
set 1, D[0]              restablece free
set 0, D[D[0] + 1]       restablece current (sigue el link dinámico)
jump D[D[1]]             salta al punto de retorno
```

**Ejemplo de la cátedra: factorial recursivo.**

```c
int n;
int fact() {
    int loc;
    if (n > 1) { loc = n--; return loc * fact(); }   // recursión + valor de retorno
    else return 1;
}
main() { get(n); if (n >= 0) print(fact()); else print("error entrada"); }
```

Con `n = 2`: se apila el RA global y de `main`, después un RA de `fact` con `loc = 2` y `n` baja a 1, después otro RA de `fact` que devuelve 1. Al volver, el primer `fact` calcula `2 * 1 = 2` y se imprime 2. Cada RA de `fact` tiene su propio `loc`.

**C4: estructura de bloques.** Controla el alcance y el tiempo de vida de las variables y divide el programa en unidades más chicas. Los bloques pueden ser **disjuntos** o **anidados**.

- **C4' (bloques como sentencias compuestas)**: `{ declaraciones; sentencias }`. Las variables son locales al bloque y visibles en los bloques anidados; una declaración interna con el mismo nombre **enmascara** a la externa. Dos formas de alocarlas:
  - **Estática**: incluir el espacio de todos los bloques dentro del RA de la unidad que los contiene; los bloques disjuntos pueden **compartir** el mismo espacio. Simple y eficiente en tiempo.
  - **Dinámica**: alocar el espacio de cada bloque cuando se ejecuta. Eficiente en espacio.
- **C4'’ (rutinas anidadas)**: una rutina se define dentro de otra (Pascal, Ada). Para resolver referencias **no locales** con alcance estático, **la cadena dinámica no sirve**: el llamador no es necesariamente quien contiene textualmente a la rutina. Se agrega el **link estático**, que apunta al RA de la unidad que **la contiene estáticamente**. La secuencia de links estáticos es la **cadena estática**. En el call se agrega una instrucción que guarda el link estático en `D[D[1] + 2]`.

RA en C4'’: `punto de retorno | link dinámico | link estático | (valor de retorno) | locales`.

Ejemplo de la cátedra: `f1` contiene a `f2`, que contiene a `f3`, y la secuencia de llamadas es `main → f1 → f2 → f3 → f2`. En `f2` se ejecuta `x = y + t + w + z`. Siguiendo la cadena estática (`f2 → f1 → global`): `x` y `w` son locales de `f2`, `t` es de `f1`, `y` y `z` son globales. Siguiendo la cadena dinámica se encontrarían las de `f3` o de `main`, que son otras variables.

**Cadena estática vs. cadena dinámica, mismo programa con distinto resultado:** A declara `b = true` y contiene a B y a C; C declara `b = false`; B imprime `b`. Si se ejecuta A → C → B: con **alcance estático** se imprime `true` (la `b` de A, que contiene a B); con **alcance dinámico**, `false` (la `b` de C, que llamó a B).

### Datos semidinámicos y dinámicos: C5

**C5' (datos semidinámicos)**: el tamaño del RA se conoce **al activar la unidad**. Ejemplo: arreglos dinámicos de Ada.

```ada
type VECTOR is array (INTEGER range <>);   -- índice irrestricto
A : VECTOR(0..N);
B : VECTOR(1..M);                          -- N y M se conocen recién en ejecución
```

- **En compilación** se reserva en el RA un **descriptor** por arreglo: un puntero a dónde estarán los datos y los límites (`li`, `ls`). El descriptor tiene tamaño estático, y todo acceso al arreglo se traduce como acceso **indirecto** a través de su puntero, con desplazamiento estático.
- **En ejecución** el RA se aloca en pasos: (1) se aloca lo de tamaño conocido y los descriptores; (2) al llegar a la declaración se calculan los límites y se **extiende el RA** con el espacio del arreglo; (3) se fija el puntero del descriptor a esa área.

**C5'’ (datos dinámicos)**: se alocan explícitamente durante la ejecución (`new p`). No pueden ir en la pila: si B crea un objeto con `new` y lo apunta un puntero de A, el RA de B se desapila al terminar pero el objeto tiene que seguir existiendo. **El tiempo de vida no depende de la sentencia de alocación: vive mientras esté apuntado.** La solución es alocarlo en la **heap**.

### Esquema dinámico: C6

**C6 (lenguajes dinámicos)**: adoptan más reglas dinámicas que estáticas, con **tipado dinámico** y **alcance dinámico**. Podrían combinar tipado dinámico con alcance estático, pero en la práctica las propiedades dinámicas se adoptan juntas. Una propiedad dinámica significa que la ligadura se hace en ejecución, no en compilación. Las referencias no locales se buscan siguiendo la cadena dinámica.

### Resumen de la cátedra: qué variables admite cada caso

| Caso | Qué agrega | Variables según tiempo de vida | Zona |
| --- | --- | --- | --- |
| C1 | Solo programa principal | Estáticas | Estática |
| C2 y C2' | Rutinas internas no anidadas, compilación separada | Estáticas | Estática |
| C3 | Recursión y valor de retorno | Automáticas (semiestáticas) | Pila |
| C4' y C4'’ | Bloques y rutinas anidadas | Automáticas (semiestáticas) | Pila |
| C5' | Datos de tamaño conocido al activar | Semidinámicas | Pila |
| C5'’ | Datos alocados explícitamente | Dinámicas | Heap |
| C6 | Tipos y alcance dinámicos | Dinámicas | Heap |

**Liberar la heap** a mano trae **referencias sueltas** y **basura**; por eso se usan recolectores de basura: por **cuenta de referencias** (PHP) o **generacional** (Java). Detalle en la clase 7.

> **Lo que se toma en el final:** comparar estático y basado en pila; por qué no hay recursión en el estático; qué agrega el RA en pila; atributos necesarios en pila; recolección de basura. Apareció en los tres finales de 2026.

## Clase 6: Rutinas, compartir datos y pasaje de parámetros

Las rutinas se comunican de dos formas: accediendo a variables que no son suyas (ambiente no local) o recibiendo parámetros. La cátedra considera mejor los parámetros, y la mayor parte de la clase es cómo viaja cada dato según el modo de pasaje.

### Rutinas

Una rutina agrupa sentencias que representan una acción abstracta: le agrega al lenguaje una “nueva sentencia”. Quien la escribe piensa en el **cómo**; quien la usa, solo en el **qué**. Una definición sirve de molde para muchas activaciones.

- **Procedimiento**: ejecuta sentencias; puede no recibir ni devolver nada; produce resultados en variables no locales o en parámetros.
- **Función**: además devuelve un valor que reemplaza a la invocación dentro de una expresión; siempre debe retornar algo e idealmente no tiene efectos colaterales.

### Dos formas de compartir datos

1. **Ambiente no local**:
   - **Implícito**: automático, según la regla de alcance (estático o dinámico). Ej.: una variable global de C.
   - **Común explícito**: el programador declara un área compartida. Ej.: `COMMON` de Fortran, variables externas de PL/1, paquetes de Ada.
2. **Parámetros**: los datos se pasan explícitamente en cada llamada. Es la forma **mejor y más clara**.

Ventajas de los parámetros sobre el ambiente no local:

- Datos **distintos en cada llamada**, más flexibilidad y abstracción.
- **Protección**: las variables no quedan visibles donde no hace falta.
- **Legibilidad y modificabilidad**: lo que se comparte está a la vista en el encabezado, y los errores son más fáciles de encontrar.

Usar mucho el ambiente no local hace perder control: cualquiera modifica cualquier cosa. “Una buena cualidad del programador es minimizar el acceso a datos no locales.”

### Parámetros reales y formales

- **Real (argumento)**: el que aparece en la **invocación**. Puede ser un valor, una expresión, una variable local, no local o global.
- **Formal**: el que aparece en la **declaración**. Es una **variable local** de la rutina.
- **Evaluación y ligadura**: en general primero se evalúan los reales y después se ligan con los formales, por **posición** o por **nombre** (Ada permite mezclar ambos). C++, Ada, Python y JavaScript admiten valores por defecto.

### Modos de pasaje de datos

| Modo | Cuándo se conectan real y formal | Formas |
| --- | --- | --- |
| IN | Solo al inicio | Por valor, por valor constante |
| OUT | Solo al final | Por resultado, resultado de función |
| IN/OUT | Al inicio y al final (o todo el tiempo) | Valor-resultado, referencia, nombre |

En todos los ejemplos el programa es `i := 3; P(i); print(i)`.

| Forma | Cómo funciona | Ejemplo | Ventaja | Desventaja |
| --- | --- | --- | --- | --- |
| Por valor | El valor del real se **copia** en el formal, que es una local. Se corta la conexión. Es el modo por defecto. | `a := a + 3` dentro de P; imprime **3** | Protege al real; sin efectos colaterales | Tiempo y espacio de la copia (grave con datos grandes) |
| Por valor constante | Como por valor, pero el formal **no se puede modificar**. No dice si copia o no. | `in` de Ada, `const` de C | Protege al real | Más trabajo para controlar que no se modifique |
| Por resultado | El formal es una local **sin valor inicial**; al terminar, su valor se **copia** al real. | P hace `a := 3 ... a := y`; imprime **5** | El real no se toca durante la ejecución | Costo de la copia; hay que inicializar el formal |
| Resultado de función | El valor devuelto reemplaza la invocación. | `return` en C y Python; asignar al nombre en Pascal (`F1 := m + 5`) |  |  |
| Valor-resultado | Se copia al entrar y se copia de vuelta al salir; en el medio se trabaja sobre la copia. | P hace `a := 4 ... a := y`; imprime **6** | Las de valor y resultado | Las de valor y resultado |
| Referencia | Se pasa la **dirección (l-valor)** del real. Todo cambio en el formal afecta **en el momento** al real. Pascal lo llama `var`. | Imprime **6** | No hay copias: eficiente con datos grandes | Acceso indirecto más lento; crea **alias**; se puede modificar el real sin querer |
| Nombre | El formal se **sustituye textualmente** por la expresión del real, que se **reevalúa cada vez que se usa**, en el ambiente del llamador. Se implementa con **thunks** (procedimientos sin nombre que evalúan el real). | Ver abajo | Flexible: evaluación diferida | Lento, difícil de implementar y de entender |

**Valor-resultado y referencia pueden dar distinto resultado.** Ejemplo de la clase, con `m := 4; B(m); write(m)` y B haciendo `j := j + 5; j := j + m; write(j, m)`:

- **Valor-resultado**: j trabaja sobre una copia: `j = 9`, después `j = 9 + 4 = 13`. Imprime `13 4`, y al salir m pasa a 13: imprime `13`.
- **Referencia**: j es m: `m = 9`, después `m = 9 + 9 = 18`. Imprime `18 18` y después `18`.

**Por nombre**: si el real es una variable simple se comporta como referencia; si es una constante, como valor; si es un elemento de arreglo o una expresión, se reevalúa cada vez. Ejemplo con `a[i] = i`, `m := 4; B(a[m])` y B haciendo `j := j + 5; m := m + 1; j := j + m`:

- `j := j + 5` → `a[4] := 4 + 5 = 9`.
- `m := m + 1` → m vale 5, así que ahora **j es `a[5]`**.
- `j := j + m` → `a[5] := 5 + 5 = 10`. Imprime `10 5`.

Con referencia, j habría quedado ligado a `a[4]` desde la llamada.

### Pasaje en cada lenguaje

| Lenguaje | Pasaje |
| --- | --- |
| C | Por valor; para simular referencia se pasan punteros; `const` para valor constante |
| C++ | Como C, más referencias (`&`) |
| Pascal | Por valor por defecto; por referencia con `var` |
| Java | Solo por valor; pero las variables de tipos no primitivos son referencias a objetos en la heap, así que en la práctica el objeto se comparte |
| PHP | Por valor por defecto; por referencia con `&` |
| Python y Ruby | Se pasa el objeto: si es inmutable actúa como por valor; si es mutable (una lista), se modifica el original |
| Ada | `in` (valor constante, por defecto), `out` (resultado), `in out` (valor-resultado para primitivos; referencia para arreglos y registros). Las funciones solo aceptan `in` |

### Rutinas como parámetro

A veces conviene pasar una rutina: por ejemplo, el algoritmo de ordenamiento a usar, o la rutina que haría de manejador en un lenguaje sin excepciones. C y Pascal lo permiten; Ada no, pero usa **unidades genéricas**.

El problema es qué **ambiente no local** usa la rutina pasada:

- **Superficial (shallow)**: el de la rutina que **la ejecuta** (la que tiene el formal). Ej.: SNOBOL.
- **Profunda (deep)**: el de donde la rutina está **declarada**. Es la natural con alcance estático y estructura de bloques.
- **Ad hoc**: el de la unidad donde está la **llamada** que la pasa. Nunca se usó.

En el ejemplo de JavaScript de la clase (sub1 declara x = 1 y sub2; sub3 declara x = 3 y llama a sub4(sub2); sub4 declara x = 4 y ejecuta sub2), `alert(x)` muestra **4** con superficial, **1** con profunda y **3** con ad hoc.

**Unidades genéricas**: unidades que se instancian con distintos tipos. Ej. en Ada: `generic type Elemento is private; package Conjuntos ...`, y luego `package Conjuntos_Enteros is new Conjuntos(Integer);`.

> **Lo que se toma en el final:** ambiente común vs. parámetros; modos de pasaje y cuál es más seguro; diferencias entre referencia y nombre con un ejemplo; valor vs. resultado.

## Clase 7: Tipos de datos y sistemas de tipos

Un **tipo** es un conjunto de valores más un conjunto de operaciones para manipularlos. Los lenguajes evolucionaron de unos pocos tipos básicos a tipos definidos por el usuario, después a tipos abstractos (TAD) y por último a clases. El **sistema de tipos** son las reglas que organizan todo eso, con el objetivo de escribir programas seguros.

### Clasificación

|  | Elementales | Compuestos |
| --- | --- | --- |
| Predefinidos | Enteros, reales, caracteres, booleanos | Strings |
| Definidos por el usuario | Enumerados, subrangos (`dias = 0..31`) | Arreglos, registros, listas |

### Tipos predefinidos

Reflejan el hardware y son una abstracción de él. Ventajas: **ocultan la representación**, permiten **verificación estática**, **desambiguan operadores** (el `+` de enteros vs. el de reales) y dan **control de precisión**. Algunos aspectos los fija la definición del lenguaje y otros la implementación (el compilador).

### Tipos definidos por el usuario

Se arman con **constructores** a partir de los predefinidos. Separan especificación de implementación. Ventajas: **legibilidad** (nombres significativos), **estructura jerárquica** (refinamiento: un `Persona` dentro de un arreglo de vecinos), **modificabilidad** (se cambia solo la definición) y **factorización** (se reusa).

| Constructor | Qué es | En los lenguajes |
| --- | --- | --- |
| Producto cartesiano | Tuplas `(a1, ..., an)` con un valor de cada conjunto | Registros y `struct`: `pol.nro_lados = 4` |
| Correspondencia finita | Función de un dominio finito (índices) a valores | Arreglos: `char digits[10]`; listas de Python |
| Unión | Un valor que puede ser de uno u otro tipo; campos mutuamente excluyentes | `union` de C |
| Unión discriminada | Unión más un **discriminante** que indica cuál variante tiene | Registros variantes de Pascal y Ada |
| Recursión | Datos de tamaño y estructura arbitraria | Listas y árboles con punteros |

En uniones y uniones discriminadas el chequeo de tipos se hace **en ejecución**. Problemas: el discriminante y la variante se pueden manejar por separado, la implementación puede no chequear y el discriminante puede omitirse.

### Punteros

Un puntero es una referencia a un objeto; una variable puntero tiene como r-valor esa referencia. Sus valores son direcciones o **nulo**. Sirven para estructuras de tamaño arbitrario, para que un dato esté en varias estructuras sin duplicarlo y para acceso a bajo nivel. Se los compara con el `goto`: amplían demasiado lo que se puede alcanzar.

**Problemas de inseguridad:**

1. **Violación de tipos**: tratar lo apuntado como otro tipo.
2. **Referencias sueltas (dangling)**: apuntan a una variable dinámica ya liberada.
3. **Punteros no inicializados**: acceso descontrolado a memoria. Se mitiga con el valor nulo (`nil`, `NULL`, `null`, `None`).
4. **Punteros y uniones**: `union { int i; int *p; }` permite usar un entero como dirección, igual que la aritmética de punteros de C. Java elimina los punteros explícitos por esto.
5. **Alias**: `p1 = &x; p2 = &x;`.
6. **Objetos perdidos (basura)**: objetos de la heap a los que ya no apunta nadie.

### Liberación de memoria

Los punteros viven en la pila (en los RA) y lo que apuntan, creado con `new`, en la **heap**. Un objeto es **accesible** si alguna variable de la pila lo apunta directa o indirectamente; si no, es **basura**.

- **Explícita**: el programador libera (`free`, `dispose`). Riesgo: si otro puntero sigue apuntando ahí, queda **suelto**. Chequearlo es caro y casi nadie lo hace.
- **Implícita (garbage collector)**: el sistema descubre la basura durante la ejecución. Es clave en lenguajes con muchas variables dinámicas (Lisp, Python). Debe ser eficiente y correr en paralelo. Algol 68, Simula, Eiffel y Java lo tienen; Ada chequea que lo apuntado no viva más que el puntero.

|  | Java | PHP |
| --- | --- | --- |
| Mecanismo | Generacional | Cuenta de referencias |
| Cómo reconoce la basura | Divide la heap en generación joven, vieja y permanente | Cada valor (contenedor `zval`) tiene `refcount` e `is_ref` |
| Algoritmo | Los objetos que sobreviven envejecen y se compactan; se eliminan los que no tienen referencias | Cuando `refcount` llega a 0, se libera |
| Variantes y problemas | Serial, Parallel, CMS, Garbage First (G1) | Tenía fugas de memoria con ciclos, corregido desde PHP 5.3 |

### Tipos abstractos de datos (TAD)

**Abstraer** es quedarse con lo esencial y ocultar el resto. Un **TAD = representación (datos) + operaciones**, y cumple:

- **Encapsulamiento**: datos y operaciones en una **única unidad sintáctica**.
- **Ocultamiento de información**: la representación y la implementación quedan ocultas al usuario.

Unidades que implementan TAD: `class` de Simula 67 (encapsula pero no oculta), módulo de Modula-2, paquete de Ada, clase de C++ y Java. La especificación formal tiene sintaxis (`Operación(Tipo, ...) → Tipo`) y semántica (axiomas).

Una **clase** es un TAD más un **segundo nivel de abstracción**: las clases se organizan en jerarquías y heredan de su superclase.

### Sistema de tipos

Conjunto de **reglas** que usa un lenguaje para estructurar y organizar sus tipos; su objetivo es escribir **programas seguros**. Hay un compromiso: **seguridad vs. flexibilidad**.

- **Provee**: mecanismos para expresar o definir tipos y asociarlos a las construcciones.
- **Define reglas** de **equivalencia** (¿dos valores tienen el mismo tipo?), **compatibilidad** (¿puedo usar este tipo acá?) e **inferencia** (¿qué tipo se deduce del contexto?).
- **Se especifica por**: tipo y momento de chequeo, reglas de equivalencia y conversión, reglas de inferencia y nivel de polimorfismo.

### Tipado estático y dinámico, fuerte y débil

Son **dos ejes independientes**:

- **Estático vs. dinámico**: **cuándo** se ligan y chequean los tipos (compilación o ejecución).
- **Fuerte vs. débil**: **qué tan estricto** es. Un lenguaje es **fuertemente tipado** si **se detectan todos los errores de tipo** (Ghezzi: el compilador puede garantizar que no habrá errores de tipo).

|  | Fuerte | Débil |
| --- | --- | --- |
| Estático | Ada, Java, Gobstones | **C** |
| Dinámico | **Python** | JavaScript |

C es estático pero débil (compila `int x = 'a' + 3.7;`, aritmética de punteros, uniones sin control). Python es dinámico pero fuerte (`"3" + 4` da `TypeError`).

### Equivalencia y compatibilidad

- **Equivalencia por nombre**: dos variables tienen el mismo tipo si se declaran **juntas** o con el **mismo nombre de tipo**. Más estricta y fácil de chequear.
- **Equivalencia por estructura**: tienen el mismo tipo si sus tipos tienen **los mismos componentes**. Más flexible y más cara.

```pascal
type T1 = array[1..10] of integer;
     T2 = array[1..10] of integer;
var  a, c: T1;   b: T2;   d, e: array[1..10] of integer;
```

`a := c` y `d := e` valen con ambas; `a := b` y `a := d` solo con equivalencia por estructura.

Un tipo es **compatible** con otro si es **equivalente** o si **se puede convertir**:

- **Coerción**: conversión implícita según reglas del lenguaje. **Widening** (entero → real, no pierde información; Pascal solo permite esta) o **narrowing** (real → entero, puede perder; algunos lenguajes avisan).
- **Casting**: conversión explícita escrita por el programador.

### Inferencia y polimorfismo

La **inferencia** deduce el tipo en vez de declararlo, a partir de un operador (`n mod m = 0` → enteros), un operando (`n * 2`), un argumento (`n: int`) o el resultado.

- **Monomórfico**: cada entidad tiene un único tipo (habría que escribir `disjuntos` para cada tipo de conjunto).
- **Polimórfico**: las entidades pueden tener más de un tipo.
  - **Ad hoc**: comportamiento distinto según el tipo: **sobrecarga** y **coerción**.
  - **Universal**: la misma operación se aplica uniformemente: **paramétrico** (tipos con parámetros, `lista(T)`) y **por inclusión** (subtipos y herencia).

> **Lo que se toma en el final:** sistema de tipos y compatibilidad; tipado estático vs. fuerte; reglas de equivalencia con ejemplos (mayo 2026); recolección de basura (junio 2026); problemas de punteros.

## Clase 8: Estructuras de control

Las estructuras de control determinan el orden en que se ejecuta un programa. Pueden ser **a nivel de unidad** (pasaje de parámetros, call-return, excepciones: se ven en otras clases) o **a nivel de sentencia**: **secuencia**, **selección** e **iteración**.

### Secuencia

Una sentencia después de otra, separadas en general por `;`. Los lenguajes **orientados a línea** (Fortran, Basic, Python, Ruby) usan una instrucción por línea y no necesitan delimitador. Las **sentencias compuestas** agrupan varias en una: `begin ... end` (Pascal, Ada) o `{ }` (C, Java).

### Asignación

Guarda en el **l-valor** de la izquierda el **r-valor** de la expresión de la derecha. Sintaxis: `A := B` (Pascal, Ada), `A = B` (C, Python, Fortran), `MOVE B TO A` (COBOL), `A ← B` (APL), `(SETQ A B)` (Lisp).

En casi todos los lenguajes una **asignación es una sentencia** y una **expresión** solo calcula un valor. **En C la asignación es una expresión con efecto colateral**: modifica la memoria y además **devuelve el valor asignado**. Consecuencias:

- **Asignación múltiple**, de derecha a izquierda: `a = b = c = 0;`.
- `if (i = 30) printf("verdadero");` es válido: asigna 30 y, como no es 0, la condición es verdadera. Confundir `=` con `==` es un error típico.
- A la izquierda tiene que haber un l-valor: `++p = *q;` y `(i < j ? z : y) = 4;` dan error porque esas expresiones devuelven un r-valor.

### Selección

**Evolución del `if`:**

1. **If lógico de Fortran**: `IF (condición) sentencia`. Un solo camino.
2. **`if then else` de Algol**: dos caminos. Al anidarlos aparece la **ambigüedad del else colgante**: en `if x>0 then if x<10 then x:=0 else x:=1000`, ¿el `else` es del primer o del segundo `if`?
3. **Soluciones**:
   - **Regla** (PL/1, Pascal, C): cada `else` se empareja con el `if` abierto **más cercano**. Elimina la ambigüedad pero cuesta leerlo si no se respeta la sangría.
   - **Cierre explícito**: `fi` (Algol 68), `end if` (Ada), `end` (Modula-2).
   - **Python**: `if ... elif ... else` con `:` y **sangría obligatoria**.

**Condicional corto (operador ternario)**: `cond ? a : b` en C; `a if cond else b` en Python.

**Circuito corto**: se evalúa de izquierda a derecha y se corta apenas se conoce el resultado (`a and false and f()` nunca llama a `f()`). Evita errores como acceder a un objeto nulo en `if (p != NULL && p->valor > 0)`. El **circuito largo** evalúa siempre todo. Python usa circuito corto.

### Selección múltiple

Reemplaza cadenas de `if ... else if ...`. La expresión que se evalúa es el **selector**.

| Lenguaje | Construcción | Características |
| --- | --- | --- |
| Pascal | `case x of v1: s1; ... else s; end;` | Selector de tipo **ordinal**; el `else` es opcional (en algunas versiones `otherwise`). **Inseguro**: no define qué pasa si el valor no está en ninguna rama. |
| Ada | `case x is when ... => ...; when others => ...; end case;` | Selector entero o enumerativo; admite rangos (`MIE..VIE`) y varias opciones (`MAR \| SAB`). **Hay que cubrir todos los valores** o poner `when others` (al final): si no, **no compila**. Es el más seguro. |
| C, C++ | `switch (x) { case v: ...; break; default: ...; }` | Etiquetas constantes (enteros o char). Al entrar a una rama **sigue ejecutando las siguientes** (*fall-through*) salvo que haya un **`break`**. `default` es opcional. |
| Ruby | `case x when ... else ... end` | Acepta cualquier expresión. Si no entra en ninguna rama y no hay `else`, la variable queda sin valor. |
| PL/1 | `SELECT; WHEN (...) ...; OTHERWISE ...; END;` | Dos formatos: con selector o con condiciones. |

```c
switch (op) {
    case '+': result = a + b; break;   // sin break seguiría con el '-'
    case '-': result = a - b; break;
    default:  result = a * b;
}
```

Omitir el `break` a propósito permite que varias etiquetas compartan código (`case 'a': case 'e': case 'i': vocales++; break;`). Olvidarlo es un error que el compilador no detecta. PHP funciona igual que C (de la bibliografía: acepta strings en los `case`, compara con `==` y `break n` sale de n estructuras).

### Iteración

**Tipo for** (se conoce la cantidad de repeticiones):

- **Fortran `DO`**: `DO 1 I = 1, 10 ... 1 CONTINUE`. Variable entera que aumenta de a 1. El original chequeaba al final, así que siempre ejecutaba al menos una vez; desde Fortran 77 se calcula antes cuántas veces ejecutar.
- **Pascal**: `for i := ini to fin do`. Cualquier tipo ordinal. **No se puede modificar** la variable de control ni los límites dentro del ciclo (da error de compilación); al salir, su valor es indefinido.
- **Ada**: `for i in 1..N loop ... end loop;`. La variable se declara sola al entrar y desaparece al salir; `in reverse` para decrementar; `exit` para salir.
- **C y C++**: `for (inicialización; condición; incremento)`. `for (;;)` es un ciclo infinito del que se sale con `break`, `goto` o `return`. C++ permite declarar la variable dentro del `for`.
- **Python**: recorre un iterable (`for x in lista:`) o un rango (`range(5)` da 0 a 4; `range(2, 5, 2)` da 2 y 4).

**Tipo while** (se repite mientras se cumpla una condición):

- **Chequeo al inicio** (puede no ejecutarse nunca): `while` de Pascal, C, Ada y Python.
- **Chequeo al final** (se ejecuta al menos una vez): `repeat ... until cond` (Pascal) y `do ... while (cond)` (C).
- **Ada**: `loop ... exit when cond; ... end loop;`.

> **Lo que se toma en el final:** asignación en C frente a otros lenguajes; uso del `break` en el `switch` de C y PHP (junio 2026); circuito corto.

## Clase 10: Excepciones

Una **excepción** es una condición inesperada o inusual que ocurre **durante la ejecución** y **no puede manejarse en el contexto local**: división por cero, índice fuera de rango, desbordamiento de pila, acceso a memoria prohibida. El manejo de excepciones permite que el programa se recupere en vez de abortar. Ejemplo histórico: el cohete **Ariane 5** explotó a los 37 segundos por un desbordamiento entero no manejado al convertir un real a un entero de 16 bits.

Estos problemas pueden atenderse con mecanismos del lenguaje (excepciones), del hardware (interrupciones) o del sistema operativo (señales). Acá interesan los del lenguaje.

### Qué debe proveer un lenguaje

1. Un modo de **definirlas**.
2. Una forma de **reconocerlas**.
3. Una forma de **lanzarlas y capturarlas**.
4. Una forma de **manejarlas** (el código del manejador).
5. Un **criterio de continuación**.

Pueden ser **implícitas** (predefinidas por el lenguaje) o **explícitas** (definidas por el programador). El **manejador** puede imprimir un error, corregir, lanzar otra excepción o terminar el programa; debe ser la solución menos perjudicial.

**Preguntas para analizar un lenguaje:** ¿qué excepciones se pueden manejar y cómo se definen? ¿cómo se lanzan? ¿cómo se definen los manejadores y cuál es su ámbito? ¿cómo se liga la excepción con su manejador? ¿a dónde se cede el control después? ¿cómo se propagan? ¿hay predefinidas? ¿qué pasa si nadie la maneja?

**Después del manejador** se puede: continuar la ejecución normal, volver a un estado anterior, propagar la excepción hacia arriba o terminar el programa.

### Los dos modelos

- **Reasunción**: el manejador corrige y la ejecución **sigue en la instrucción siguiente a la que falló**. Solo **PL/1**.
- **Terminación**: el manejador se ejecuta pero **no se vuelve** al punto del error: termina el bloque o la unidad y se sigue **después del manejador**. Es el más usado: **Ada, CLU, C++, Java, Python, PHP**.

### Propagación

Si donde ocurrió la excepción no hay manejador, se busca en otro lado:

- **Estática**: en los bloques que **contienen textualmente** a la instrucción que falló (try anidados).
- **Dinámica**: la unidad termina y la excepción se levanta de nuevo **en la unidad que la llamó**, siguiendo la cadena de llamadas.

### Comparación de lenguajes

|  | PL/1 | Ada | CLU | C++ | Java | Python | PHP |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Modelo | Reasunción | Terminación | Terminación | Terminación | Terminación | Terminación | Terminación |
| Definir | `CONDITION` | `E : exception;` | En el encabezado: `signals (e1, e2)` | Cualquier tipo u objeto | Clases que heredan de `Exception` (`Throwable`) | Clases | Clases que heredan de `Exception` |
| Lanzar | `SIGNAL CONDITION(e)` | `raise e;` | `signal e` | `throw` | `throw` | `raise` | `throw` |
| Manejador | `ON CONDITION(e) manejador` | `exception when e => ...; when others => ...` al final de la unidad | `<sentencia> except when e: ... end` | `try { } catch (T e) { }` | `try / catch / finally` | `try / except` | `try / catch / finally` |
| Propagación | Ligadura dinámica al último `ON` ejecutado | Dinámica | Un nivel al llamador; ahí, estática | A los try externos y luego al llamador | A los try externos y luego al llamador | Primero estática, luego dinámica | Al primer `catch` que coincida |
| Si nadie la maneja | Manejador por defecto | Sube hasta el principal (puede quedar anónima) | Se levanta `failure` | `terminate()` | Termina con la traza | Termina con el mensaje estándar | Error fatal “Uncaught Exception” |

### PL/1 (reasunción)

- Fue el **primer lenguaje** con manejo de excepciones; las llama **CONDITIONS**.
- `ON CONDITION(nombre) manejador` declara el manejador (una instrucción o un bloque `BEGIN ... END`); `SIGNAL CONDITION(nombre)` la lanza.
- Tiene excepciones predefinidas con manejador por defecto, como `ZERODIVIDE`.
- **Ligadura dinámica**: los manejadores se **apilan** a medida que se ejecutan los `ON`, y la excepción se liga con el **último** definido. El alcance de un manejador termina con la unidad que lo declaró.

### Ada (terminación, propagación dinámica)

- Se declaran como variables (`MiError : exception;`) con el mismo alcance que la unidad.
- Los manejadores van al final de un bloque, subprograma, paquete o tarea, después de `exception`. `when others` captura todo lo demás y va al final (cuidado: entran todas las restantes).
- Predefinidas: `Constraint_Error` (rangos, índices, división por cero), `Program_Error`, `Storage_Error`, `Tasking_Error`, `Name_Error`.
- **Propagación**: si la unidad tiene manejador, se ejecuta y la unidad termina. Si no, la unidad termina y la excepción se levanta **en quien la llamó**. Si sale del alcance de su nombre queda **anónima** y solo la atrapa `when others`.
- `raise;` solo dentro de un manejador relanza la misma excepción hacia arriba.
- **Simular reasunción**: encerrar la instrucción que puede fallar en un bloque interno con `declare ... begin ... exception ... end;`. La excepción termina solo ese bloque y la ejecución sigue con lo que está debajo.

### CLU (terminación, el llamador maneja)

- Solo los **procedimientos** lanzan excepciones, y deben **declararlas en el encabezado**: `p = proc() signals (error1)`.
- **Un procedimiento no puede manejar sus propias excepciones**: al lanzar una, termina y vuelve al **llamador inmediato**, que tiene que manejarla.
- Los manejadores se asocian a sentencias: `<sentencia> except when e1: ... when others: ... end`.
- En el llamador se busca **estáticamente** en las sentencias que contienen a la llamada. Si no hay manejador ahí, se levanta la predefinida **`failure`** y termina el programa.
- Se pueden pasar parámetros a los manejadores y relanzar una vez con **`resignal`**.

### C++

- `try` marca el bloque, `catch(Tipo)` define el manejador y `throw` lanza (se pueden pasar parámetros: `throw MiExcepcion(...)`).
- Si no hay `catch` que coincida, se propaga a los try externos; si nadie la maneja se llama a `terminate()` (que aborta y se puede redefinir).
- La interfaz puede listar qué lanza: `void rutina() throw (Ayuda, Zerodivide);`. Si lanza otra, se llama a `unexpected()`. Sin lista, puede lanzar cualquiera; con `throw()` vacío, ninguna.

### Java

- Las excepciones son **objetos**, instancias de `Throwable` o sus subclases (`Error`, `Exception`).
- Cinco palabras clave: `try`, `catch`, `throw`, `throws` (los métodos declaran lo que pueden lanzar) y `finally` (se ejecuta siempre).
- Los `catch` se prueban en orden: van de lo más específico a lo más general.

### Python

```python
while True:
    try:
        x = int(input("Ingrese un número: "))
        break
    except ValueError:
        print("No era válido. Intente de nuevo.")
```

Se ejecuta el `try`; si ocurre una excepción, se saltea el resto y se busca un `except` del tipo. Si no hay, busca **estáticamente** en try que lo contengan y después **dinámicamente** en quien lo llamó; si nadie la maneja, el programa termina con el mensaje estándar. Se lanza con `raise`.

### PHP

Terminación; `try` con al menos un `catch`, y `finally` opcional. Lo lanzado debe ser una instancia de `Exception` o una subclase. Si nadie la captura hay un error fatal, salvo que se haya definido `set_exception_handler()`.

> **Lo que se toma en el final:** qué analizar de un lenguaje; reasunción de PL/1; comparar la propagación de dos lenguajes (Ada vs. CLU) y decir cuál es más seguro; formas de propagación con pseudocódigo; simular reasunción. Apareció en los tres finales de 2026.

## Clase 11: Paradigmas y lenguajes de scripting

Un **paradigma** es un estilo de desarrollo de programas, un modelo para resolver problemas. Cada lenguaje se encuadra en uno o varios paradigmas según el tipo de órdenes que permite, y eso se ve en su sintaxis. Es el tema más preguntado: apareció en 10 de los 12 finales.

### Mapa de paradigmas

| Paradigma | Un programa es... | Describe | Ejemplos |
| --- | --- | --- | --- |
| Imperativo | Sentencias que modifican el estado | **Cómo** resolver (los pasos) | C, Pascal, Ada |
| Declarativo: lógico | Hechos y reglas (aserciones lógicas) | **Qué** se sabe | Prolog |
| Declarativo: funcional | Funciones que se componen | **Qué** valor calcular | Haskell, Lisp, ML |
| Orientado a objetos | Objetos que se envían mensajes | Entidades y su comportamiento | Smalltalk, Java, C++ |
| Dirigido por eventos | Respuestas a sucesos externos (acciones del usuario) | Qué hacer ante cada evento | Interfaces gráficas |
| Orientado a aspectos | Módulos independientes, cada uno con una responsabilidad | Incumbencias separadas | AspectJ |

### Paradigma lógico

Es **declarativo**: el programa es una serie de **aserciones lógicas** y el conocimiento se representa con **hechos y reglas**. El lenguaje más usado es **Prolog**.

**Elementos:**

- **Término**: la sintaxis básica.
- **Variables**: elementos indeterminados que se pueden sustituir por cualquier otro; empiezan con **mayúscula** (`humano(X)`).
- **Constantes**: elementos determinados; strings en **minúscula** (átomos) o dígitos (`humano(juan)`).
- **Término compuesto**: un **functor** con argumentos entre paréntesis (`tamaño(4, 5)`). La **aridad** es la cantidad de argumentos; si ninguno es variable, es una **estructura**.
- **Listas**: `[]` es la vacía; `[X|Y]` tiene cabeza X y cola Y.

**Cláusulas de Horn**: un programa es una secuencia de cláusulas.

- **Hecho**: expresa una verdad o relación: `tiene(coche, ruedas).`, `longitud([], 0).`
- **Regla**: `conclusión :- condición.` (`:-` se lee “si”, y las comas son AND).
- **Consulta (query)**: lo que se quiere responder: `?- longitud([rojo, verde, azul], X).`

```prolog
longitud([], 0).
longitud([X|Y], N) :- longitud(Y, M), N = M + 1.
?- longitud([rojo, verde, azul], X).      % X = 3
```

**Ejecución**: el programa es una especificación de lo que se sabe y la consulta es el objetivo. La respuesta es **YES** si la consulta se puede **deducir** de los hechos y reglas. Si un camino falla, se prueba otro (backtracking):

```prolog
rel(a, b).  rel(a, c).  rel(b, f).  rel(f, g).
clos(X, Y) :- rel(X, Y).
clos(X, Y) :- rel(X, Z), clos(Z, Y).
?- clos(a, f).
% rel(a, f) falla → se prueba rel(a, Z), clos(Z, f) con Z = b → rel(b, f) → YES
```

### Paradigma orientado a objetos

**“Un programa es un conjunto de objetos que interactúan mandándose mensajes.”**

- **Objeto**: entidad con **estado interno** y **comportamiento**; equivale a un dato abstracto.
- **Mensaje**: pedido de un objeto a otro para que ejecute uno de sus métodos. **Todo** el procesamiento se activa por mensajes.
- **Método**: programa asociado a un objeto que solo se ejecuta al recibir un mensaje.
- **Clase**: tipo definido por el usuario con estructura y operaciones. Es el **primer nivel de abstracción** (estructura, comportamiento y ocultamiento). Cada objeto creado es una **instancia**.
- **Herencia (generalización/especialización)**: **segundo nivel de abstracción**: las clases se organizan en jerarquías y una subclase hereda todo de su superclase (Empleado hereda de Persona y agrega `curriculum` y `cuil`).
- **Polimorfismo**: objetos de distintas clases responden a mensajes con el mismo nombre (`3 + 5` suma, `"Buenos" + "días"` concatena).
- **Binding dinámico**: el método que responde a un mensaje se decide en ejecución.
- **Lenguajes híbridos**: C++ extiende C con clases, ocultamiento y herencia, pero conserva lo imperativo.

### Programación orientada a aspectos

Apunta a dividir el programa en **módulos independientes**, cada uno con una responsabilidad bien definida. De la bibliografía: resuelve las **incumbencias transversales** (logging, seguridad, transacciones), que en orientación a objetos quedan repetidas y mezcladas en muchas clases. Se escriben en un **aspecto** que dice **qué** código ejecutar (*advice*) y **dónde** (*pointcuts*), y un proceso de **tejido** (*weaving*) lo inserta. **Complementa** a la orientación a objetos.

### Paradigma funcional

Basado en **funciones**. Se usa en inteligencia artificial, matemática, lógica y procesamiento paralelo.

- **Ventajas**: vista uniforme de programa y función, funciones como datos, sin efectos colaterales, manejo automático de memoria.
- **Desventaja**: ineficiencia de ejecución.
- **Características**: funciones primitivas y formas funcionales, **semántica basada en valores**, **transparencia referencial**, combinación por **composición** y funciones de primer orden (se pasan y se devuelven como valores).

**Función**: correspondencia `f: A → B`; a cada elemento de A le toca uno solo de B. Se distingue el **valor** de la **definición**: `doble x = x + x` y `doble' x = 2 * x` son dos definiciones de la misma función. El tipo puede declararse (`cuadrado :: num → num`) o **inferirse**.

**Expresiones y valores**: la expresión es la noción central, y **una expresión es su valor**, que depende solo de sus subexpresiones. Una **variable** es una variable matemática, no una celda de memoria. **Transparencia referencial**: dos expresiones iguales dan siempre el mismo valor; no hay efectos laterales.

**Script**: lista de definiciones que se evalúan (`?cuadrado (3 + 4)` da 49) y se pueden combinar o ampliar.

**Evaluación por reducción**: se simplifica hasta la **forma canónica**; el resultado no depende del orden. Lo que no se puede reducir (`1/0`) vale **bottom** (⊥, indefinido).

```
cuadrado (3 + 4)            cuadrado (3 + 4)
=> cuadrado 7               => (3 + 4) * (3 + 4)
=> 7 * 7                    => 7 * (3 + 4)
=> 49                       => 7 * 7  => 49
```

- **Orden aplicativo**: evalúa siempre primero los argumentos, aunque no se necesiten.
- **Orden normal (lazy)**: no evalúa un argumento hasta que se necesita, y una expresión compartida no se evalúa más de una vez.

**Tipos**: **básicos** (`num`, `bool`, `char`) y **derivados** (`(num, char)`, `num → char`). Toda función tiene un tipo. **Polimórficos**: `id x = x` tiene tipo `β → β`; `letra x = 'A'` tiene tipo `β → char`.

**Currificación**: reemplaza un argumento estructurado por argumentos simples, de a uno.

```
Suma (x, y) = x + y      tipo: (num, num) → num
Suma' x y   = x + y      tipo: num → (num → num)
```

`Suma' 1` es una función que suma 1; aplicada a 2 da 3. Permite la **aplicación parcial**.

**Cálculo lambda**: modelo formal para definir funciones, independiente de la sintaxis de cada lenguaje. Tres clases de expresiones: un identificador o constante (`x`, `3`), una definición (`λx. x + 1`) y una aplicación (`(λx. x * x * x) 2` da 8).

### Comparaciones que se toman

|  | Imperativo | Funcional | Lógico |
| --- | --- | --- | --- |
| Programa | Secuencia de sentencias | Definiciones de funciones | Hechos y reglas |
| Enfoque | Cómo | Qué (un valor) | Qué (una relación) |
| Variable | Celda de memoria modificable | Valor matemático fijo | Incógnita que se liga por unificación |
| Ejecución | Cambios de estado | Reducción de expresiones | Deducción con backtracking |
| Control | Explícito: secuencia, selección, iteración | Composición y recursión | Implícito, lo maneja el motor |
| Efectos colaterales | Sí | No (transparencia referencial) | No |
| Resultado | Estado final de la memoria | Un valor | Sí/no y los valores que hacen verdadera la consulta |

### Lenguajes de scripting

Los lenguajes tradicionales construyen aplicaciones completas y buscan eficiencia y detección estática de errores. Los de **scripting** buscan **combinar (“pegar”) programas existentes** (*glue languages*), con desarrollo rápido y chequeo dinámico. Al principio eran archivos de comandos interpretados (llamadas al sistema); después sumaron variables y control hasta ser lenguajes completos (Perl, Python, PHP, JavaScript). Ousterhout (creador de Tcl): no se escriben aplicaciones desde cero, se combinan componentes.

- **Objetivos**: pegar programas, desarrollo y evolución rápidos, editores livianos, ser **interpretados** (la eficiencia no es crítica) y alta funcionalidad en áreas específicas.
- **Características**: procesamiento de strings y reportes (expresiones regulares), soporte de interfaces gráficas, **tipado dinámico** (más simple pero menos seguro y eficiente), pocas declaraciones y reglas de alcance simples (en Perl todo es global por defecto; en PHP y Tcl, local; en Python, es local lo que se asigna en el bloque), y tipos de alto nivel: listas, tuplas, conjuntos, diccionarios.
- En Perl el valor se interpreta según el contexto: con `$a = "4"`, `$a . 3` da `43` y `$a + 3` da `7`.
- **Dominios**: shells, procesamiento de texto, matemática y estadística, extensión de aplicaciones y la web (CGI, scripts en el servidor y en el cliente).
- **JavaScript**: creado para Netscape, estandarizado como ECMA-262; sintaxis parecida a Java pero con tipado dinámico; objetos con herencia por prototipos; manipula el HTML.
- **Python**: libre, interpretado, multiplataforma, multiparadigma, **fuertemente y dinámicamente tipado**; las variables nacen al asignarlas.

> **Lo que se toma en el final:** comparar imperativo, funcional y lógico; características del lógico; funcional con transparencia referencial y currificación; filosofía de la orientación a objetos y qué se puede simular en un lenguaje imperativo; objetos vs. aspectos (agosto 2026). Scripting no apareció en ningún final.
