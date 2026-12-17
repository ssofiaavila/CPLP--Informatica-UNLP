# Guía de preguntas de finales de CyPLP con respuestas

## Sintaxis

### 1. Describa las situaciones que hacen que una gramática sea ambigua y cómo detectarla. ¿Qué tipo de sintaxis (abstracta, concreta o pragmática) debe considerarse?

*Agosto 2026*

Una gramática es **ambigua** cuando una misma sentencia tiene **más de un árbol de derivación**. Situaciones típicas:

- **Producciones recursivas de ambos lados sin precedencia ni asociatividad**: con `<exp> ::= <exp> + <exp> | <exp> * <exp> | <id>`, la sentencia `a + b * c` se puede leer como `(a + b) * c` o `a + (b * c)`.
- **El else colgante**: en `if x>0 then if x<10 then x:=0 else x:=1000` el `else` puede pertenecer a cualquiera de los dos `if`.

**Cómo detectarla**: encontrando una cadena con dos árboles (o dos derivaciones por izquierda) distintos. Señales de alerta: un no terminal recursivo a izquierda y a derecha en la misma producción, o construcciones opcionales anidadas. **(bibliografía)** No hay un algoritmo general que decida si una gramática es ambigua; se buscan contraejemplos.

**Cómo se resuelve**: con un nivel por precedencia y recursión de un solo lado (`<exp> ::= <exp> + <term> | <term>`, `<term> ::= <term> * <factor> | <factor>`), con una regla (el `else` va con el `if` más cercano) o con una marca de cierre (`end if`).

**Tipo de sintaxis**: la **abstracta**, porque la ambigüedad es un problema de **estructura**: la misma cadena concreta corresponde a dos estructuras distintas y por lo tanto a dos significados. La concreta no es el problema (los símbolos son los mismos), aunque se puede tocar para resolverla (`fi`, `end if`, `{ }`). La pragmática ayuda a elegir la solución más legible.

### 2. Cite al menos dos características que debería tener la sintaxis de un lenguaje. Justifique.

*Agosto 2016 y sin fecha*

Las características son **legibilidad, verificabilidad, facilidad de traducción y falta de ambigüedad**.

- **Legibilidad**: el programa debe poder leerse y entenderse. Un código claro tiene menos errores y es más fácil de mantener. Ayudan las palabras reservadas significativas, los comentarios y los cierres como `end if`.
- **Falta de ambigüedad**: cada construcción debe tener una sola interpretación; si no, el programador y el compilador pueden entenderla distinto (else colgante).
- **Verificabilidad**: tiene que ser posible comprobar que el programa es correcto.
- **Facilidad de traducción**: el compilador debe poder procesarlo fácil y rápido.

### 3. Defina sintaxis abstracta, concreta y pragmática. Ejemplifique.

*Agosto 2015, agosto 2016*

- **Abstracta**: la **estructura** de la construcción, sin importar con qué símbolos se escribe.
- **Concreta**: la parte **léxica**: los símbolos concretos.
- **Pragmática**: el **uso práctico**: qué es más legible o propenso a errores.

```
while (x != y) { ... }              // C
while x <> y do begin ... end        { Pascal }
```

Abstracta: iguales (*while condición bloque*). Concreta: distintas (`!=`/`<>`, `{}`/`begin end`, paréntesis/`do`). Pragmática: `<>` es más legible; omitir las llaves si hay una sola sentencia lleva a errores al agregar otra.

### 4. ¿Qué es BNF y EBNF? Diferencias y ejemplo.

*Septiembre 2015*

- **BNF**: metalenguaje formal para describir la sintaxis con una gramática **libre de contexto**. Metasímbolos: `< >` (no terminal), `::=` (se define como), `|` (alternativa). Las repeticiones se expresan con **recursión**.
- **EBNF**: BNF extendida, agrega `[ ]` (opcional), `( | )` (elegir una), `{ }` (repetición; `*` cero o más, `+` una o más).

Tienen **el mismo poder expresivo**; EBNF elimina la recursión y es más corta y legible.

```
BNF:   <enterosig> ::= + <entero> | - <entero> | <entero>
       <entero>    ::= <digito> | <entero> <digito>
EBNF:  <enterosig> ::= [ (+|-) ] <digito> { <digito> }*
```

### 5. ¿Qué diferencia hay entre BNF y gramática de atributos?

*Septiembre 2015*

- **BNF** es **libre de contexto**: describe solo la **forma** (sintaxis). Acepta `int e; a := b + c;` aunque `a` no esté declarada o los tipos no coincidan.
- La **gramática de atributos** (Knuth) es **sensible al contexto**: parte de una gramática tipo BNF y asocia **atributos** a los símbolos (tipo, valor, lugar en memoria) y **reglas semánticas** a las producciones. Describe la **semántica estática**: tipos, variables declaradas, duplicados. Ej.: `decl → tipo lista-var` con `lista-var.at = tipo.at`.

### 6. ¿Qué significa que una gramática BNF o EBNF sea libre de contexto? Ejemplifique.

*Junio 2015*

Significa que cada producción se aplica **sin mirar lo que rodea** al símbolo: el lado izquierdo es un solo no terminal y se puede reemplazar siempre igual, esté donde esté. Por eso la gramática solo controla la **forma** del programa, no su contexto.

Ejemplo: con una gramática de declaraciones y asignaciones, `int e; a := b + c;` es sintácticamente válido aunque `a` no esté declarada, `e` se declare dos veces o `b` y `c` sean de tipos incompatibles. Detectar eso requiere saber qué se declaró antes (el contexto), y eso lo hace la semántica estática con una gramática **sensible al contexto** (gramática de atributos; Algol 68 la usaba).

### 7. ¿Qué analizan las reglas léxicas?

*Junio 2015*

Indican **cómo formar las palabras (words) del lenguaje a partir de los caracteres del alfabeto**: identificadores, palabras reservadas, operadores, números, literales, comentarios. Por ejemplo: si un identificador empieza con letra, si se distinguen mayúsculas (C y Python sí, Pascal no), si “distinto” se escribe `!=` o `<>`. Las verifica el **analizador léxico (scanner)**, que divide el programa en tokens, descarta blancos y comentarios y da error si algo no es una categoría léxica válida. Las **reglas sintácticas**, en cambio, dicen cómo combinar esas words en expresiones y sentencias.

### 8. Sintaxis y semántica estática: qué analiza cada una y cómo se expresan.

*Sin fecha*

- **Sintaxis**: reglas de **cómo se escribe** un programa. Analiza la **forma**: reglas léxicas y sintácticas. Se expresa con gramáticas libres de contexto: **BNF, EBNF y diagramas sintácticos (Conway)**. Ej.: `while x <> y do` es válido en Pascal.
- **Semántica estática**: reglas que se verifican **en compilación** y dependen del **contexto**. Analiza las formas válidas: variables declaradas, sin duplicados, tipos compatibles. Se expresa con **gramáticas de atributos**. Ej.: `a := b + c` con `a` no declarada es sintácticamente correcto pero falla en semántica estática.

En el compilador, la sintaxis la revisan el scanner y el parser; la semántica estática, el analizador semántico.

## Semántica

### 9. ¿Qué formas de definir la semántica de un lenguaje conoce?

*Sin fecha*

- **Semántica estática**: se define formalmente con **gramáticas de atributos**.
- **Semántica dinámica**: no hay una herramienta estándar como BNF. Hay tres enfoques:
  - **Axiomática** (formal): el programa es una máquina de estados y cada sentencia se rodea de **predicados** (precondición y poscondición). Sirve para probar corrección. Ej.: `{b ≠ 0} c := a / b {a = b*c + r y r < b}`.
  - **Denotacional** (formal): asocia a cada construcción una **función matemática** recursiva. Ej.: `F(<N>0) = 2·F(<N>)`, `F(<N>1) = 2·F(<N>) + 1`; el binario `110` da 6.
  - **Operacional** (no formal): traduce cada construcción a un lenguaje de bajo nivel sobre una **máquina abstracta** (SIMPLESEM); los cambios de estado son el significado. Es la que usa la materia.

La axiomática describe los estados con predicados; la denotacional, con funciones.

### 10. Defina y diferencie semántica estática y dinámica. Muestre con un ejemplo dónde se presentan errores.

*Agosto 2016, febrero 2024, sin fecha*

|  | Estática | Dinámica |
| --- | --- | --- |
| Cuándo | Antes de ejecutar (compilación) | Durante la ejecución |
| Qué describe | Las formas válidas según el contexto (nombres y tipos) | El efecto de ejecutar cada construcción |
| Errores típicos | Variable no declarada o declarada dos veces; tipos incompatibles; condición de un `if` que no es booleana | División por cero; índice fuera de rango |
| Cómo se define | Gramática de atributos | Axiomática, denotacional, operacional |

```c
int notas[10];
int i;
notas[i] = x;      // error ESTÁTICO: x no está declarada (no compila)
notas[15] = 3;     // error DINÁMICO: compila, pero al ejecutar sale del rango
int y = 10 / i;    // error DINÁMICO si i vale 0 al ejecutar
```

Un programa solo se ejecuta si es correcto en sintaxis y en semántica estática; los errores dinámicos aparecen recién al correrlo y dependen de los datos.

### 11. Semántica operacional: enumere sus elementos principales y describa dos.

*Sin fecha*

**Elementos**: (1) el **procesador abstracto SIMPLESEM**, (2) su **conjunto de instrucciones** (`set`, `jump`, `jumpt`), (3) la **instancia de unidad** (segmento de código + registro de activación), (4) el **punto de retorno** y (5) el **ambiente de referencia** (local y no local).

- **SIMPLESEM**: máquina con memoria de código `C`, memoria de datos `D` (y es el l-valor, `D[y]` el r-valor) y un `ip` a la próxima instrucción. Su ciclo: tomar `C[ip]`, incrementar ip, ejecutar.
- **Instancia de unidad**: la rutina en ejecución. El **segmento de código** tiene las instrucciones (contenido fijo) y el **registro de activación** los datos locales y el punto de retorno (contenido cambiante).

### 12. ¿Para qué sirve el procesador abstracto?

*Sin fecha*

Para **describir la semántica operacional**: cada construcción del lenguaje se traduce a instrucciones de esta máquina simple, y el **efecto** de esas instrucciones (los cambios en su memoria) **es el significado** de la construcción. Permite estudiar cómo se ubican y acceden los datos y cómo funcionan las llamadas **sin depender del hardware real**. Tiene memoria de código (C), memoria de datos (D), un puntero de instrucción (ip) e instrucciones como `set`, `jump` y `jumpt`.

## Variables, ligadura y alias

### 13. Describa el concepto de ligadura y su función. Describa la ligadura estática y la dinámica.

*Sin fecha*

La **ligadura (binding)** es la **asociación entre una entidad y uno de sus atributos** (una variable con su tipo, con su lugar de memoria, con su valor). Su función es fijar esos atributos, que tienen que tener valor **antes de usar la entidad**. Los lenguajes difieren en **cuándo** se liga cada atributo y en su **estabilidad**.

Momentos: **definición del lenguaje** (la palabra `int`), **implementación** (cómo se representa un entero), **compilación** (en `int a;` se liga el tipo) y **ejecución** (el valor y el lugar de memoria de `a`).

- **Estática**: se establece antes de ejecutar y **no cambia**. Ej.: el tipo de `a` en `int a;`. Es más eficiente y segura (errores en compilación).
- **Dinámica**: se establece en ejecución y **puede cambiar** según las reglas del lenguaje. Ej.: el valor de cualquier variable; el tipo en Python (`x = 5` y después `x = "hola"`). Es más flexible.
- **Excepción**: las constantes de Ada se ligan en ejecución pero después no cambian.

### 14. Enumere los atributos de una variable y descríbalos.

*Abril 2016, agosto 2016, sin fecha*

Una variable es una abstracción de una celda de memoria con atributos **⟨nombre, alcance, tipo, l-valor, r-valor⟩**:

- **Nombre**: identificador para referenciarla. Decisiones de diseño: longitud, caracteres permitidos, si distingue mayúsculas, palabras reservadas.
- **Alcance**: rango de instrucciones donde el nombre es conocido; estático (por el texto) o dinámico (por la ejecución).
- **Tipo**: conjunto de valores y operaciones permitidas; la protege de operaciones indebidas.
- **L-valor**: área de memoria ligada; su **tiempo de vida** es el período en que existe esa ligadura.
- **R-valor**: el valor guardado en el l-valor, interpretado según el tipo.

En `x := x + 1`, la `x` de la izquierda usa el l-valor y la de la derecha el r-valor.

### 15. Clasifique las variables según cada uno de sus atributos.

*Marzo 2016, sin fecha*

- **Nombre**: no clasifica en sí; las variables **anónimas** no tienen nombre y se acceden por puntero.
- **Alcance**: **estático** (C, Pascal, Ada, Python) o **dinámico** (APL, Lisp original, Perl); y **local**, **no local** o **global**.
- **Tipo**: ligadura **estática** (explícita `int x;`, implícita por reglas como en Fortran, o inferida en funcionales) o **dinámica** (Python, JavaScript); tipo predefinido, definido por el usuario o TAD.
- **L-valor**: **estática**, **automática**, **semidinámica**, **dinámica explícita** y **persistente**.
- **R-valor**: **variable** o **constante**; sin inicializar, con valor por defecto o inicializada en la declaración.

### 16. Clasifique las variables por su tiempo de vida. Si una variable es puntero, ¿qué tipo de variable es? ¿Qué problemas traen los punteros además de los alias?

*Noviembre 2014, junio 2015, agosto 2015, abril 2016, agosto 2016*

**Clasificación por tiempo de vida:**

- **Estáticas**: se alocan antes de ejecutar y viven todo el programa; son sensibles a la historia. Ej.: `static` de C, globales.
- **Automáticas (semiestáticas)**: se alocan al activar la unidad y se liberan al terminar; viven en el RA, en la pila. Ej.: locales de una función.
- **Semidinámicas**: como las automáticas, pero su tamaño se conoce recién al activar la unidad. Ej.: `a: array(1..n)` en Ada.
- **Dinámicas explícitas**: se alocan con `new` o `malloc` en cualquier momento y viven hasta que se liberan; están en la heap y son anónimas.
- **Persistentes**: su vida no depende de la ejecución (archivos, bases de datos).

**El puntero**: la variable puntero en sí es una variable común: **automática** si es local (vive en la pila mientras su unidad está activa) o estática si es global. Lo que apunta es normalmente una variable **dinámica explícita** en la heap, que vive hasta que se la libera, independientemente del puntero.

**Problemas (además de alias):**

1. **Referencias sueltas**: `p = q; free(q);` → `p` apunta a memoria liberada.
2. **Objetos perdidos (basura)**: `p = malloc(...); p = malloc(...);` → el primer bloque queda inaccesible y no se puede liberar.
3. **Punteros no inicializados**: acceso descontrolado a memoria; se mitiga con nulo (`nil`, `NULL`).
4. **Violación de tipos**: tratar lo apuntado como otro tipo, con aritmética de punteros o uniones `{int i; int *p;}`.

### 17. Estática, global, constante y puntero: relacione cada concepto con los atributos de la variable.

*Sin fecha*

Cada uno describe la ligadura de **un atributo distinto**:

- **Estática → l-valor (tiempo de vida)**: memoria alocada antes de ejecutar y ligada todo el programa. Conserva su valor entre llamadas: `void cuenta() { static int c = 0; c++; }` cuenta 1, 2, 3...
- **Global → alcance**: declarada en el principal y conocida en todas las unidades (salvo que alguna la tape).
- **Constante → r-valor**: el valor queda congelado. Pascal lo liga en compilación; Ada puede ligarlo en ejecución pero estable.
- **Puntero → tipo y r-valor**: es de tipo puntero y su r-valor es el l-valor de otro objeto, en general una variable anónima en la heap.

Como afectan atributos distintos, se pueden combinar: una estática puede ser local, un puntero puede ser constante (`int * const p = &x;`).

### 18. ¿Es lo mismo una variable global que una estática? ¿Qué relación tienen?

*Noviembre 2014, sin fecha*

**No.** **Global** habla del **alcance** (dónde se ve el nombre); **estática** habla del **tiempo de vida** (cuánto existe la memoria). Una global **suele ser estática** porque cualquier unidad puede usarla, pero una estática **no tiene por qué ser global**:

```c
int total = 0;               // global y estática
void contador() {
    static int veces = 0;    // estática pero LOCAL: vive todo el programa,
    veces++;                 // conserva su valor y solo se ve en contador()
}
```

### 19. ¿Son similares las constantes y las variables estáticas? ¿Qué diferencias semánticas tienen?

*Noviembre 2014, febrero 2016, sin fecha*

**No**: fijan atributos distintos.

- **Estática**: fija el **l-valor**. La dirección no cambia en toda la ejecución, pero **el valor sí puede cambiar**.
- **Constante**: fija el **r-valor**. **El valor no puede cambiar**; su memoria puede ser estática o no.

```c
static int c = 0;   c = 5;       // válido
const int MAX = 10; MAX = 20;    // error
```

Lo único que comparten es la idea de “algo que no cambia”, pero aplicada a cosas distintas. Además, la constante puede ligarse en compilación (Pascal) o en ejecución de forma estable (Ada: `N : constant Integer := F(x);`).

### 20. ¿Por qué se recomienda el uso de constantes?

*Sin fecha*

- **Legibilidad**: `MAX_ALUMNOS` dice más que un `50` suelto.
- **Modificabilidad**: si el valor cambia, se cambia en un solo lugar.
- **Confiabilidad**: el compilador impide modificarla por accidente.

### 21. Diferencias semánticas entre variable estática y semiestática (automática).

*Sin fecha*

- **Estática**: una única dirección fija asignada **antes de ejecutar**, que se conserva **todo el programa**. **Una sola instancia**: es sensible a la historia y no permite recursión.
- **Semiestática**: su tamaño y su desplazamiento dentro del RA se conocen al compilar, pero la memoria se aloca **al activar la unidad** y se libera al terminar. **Una instancia por activación**: permite recursión y arranca de cero en cada llamada.

### 22. Variables semiestáticas: ¿en qué esquema se implementan y qué tienen en común con las semidinámicas?

*Noviembre 2014*

Se implementan en el esquema **basado en pila**: se crean en el RA cuando la unidad se activa y desaparecen cuando termina. En el esquema estático no pueden existir, porque allí no hay creación ni destrucción de memoria en ejecución.

**En común con las semidinámicas**: ambas se alocan al activar la unidad, viven mientras está activa, se liberan al terminar, están en la pila y hay una instancia por activación.

**Diferencia**: el tamaño de la semiestática se conoce **al compilar** (va en un offset fijo del RA). El de la semidinámica se conoce recién **al activar la unidad** (Ada: `a: array(1..n)` con `n` parámetro); en el RA queda un **descriptor** y los datos se ubican encima, en la pila.

### 23. Variables automáticas, semidinámicas y dinámicas: diferencias respecto del l-valor.

*Sin fecha*

|  | Automática | Semidinámica | Dinámica |
| --- | --- | --- | --- |
| Cuándo se aloca | Al activar la unidad | Al activar la unidad | En cualquier momento (`new`, `malloc`) |
| Tamaño | Conocido al compilar | Conocido al activar la unidad | Puede cambiar en ejecución |
| Dónde | Pila, offset fijo en el RA | Pila: descriptor en el RA y datos encima | Heap; en la pila solo el puntero |
| Cuándo se libera | Al terminar la unidad | Al terminar la unidad | Explícitamente o por recolector de basura |
| Ejemplo | `int i;` local | `a: array(1..n)` en Ada | Nodo de una lista |

### 24. En un fragmento de C con `int x = 0;` y `static int y = 0;` dentro de una función, ¿qué diferencias semánticas y de resultado hay?

*Agosto 2016*

```c
int prueba() {
    int x = 0;
    static int y = 0;
    x = x + 1;
    return (x + y);
}
```

- **`x` es automática**: se crea en el RA de `prueba` en cada llamada, se inicializa en 0 cada vez y desaparece al terminar. Su alcance y su tiempo de vida coinciden con la activación.
- **`y` es estática local**: se aloca una sola vez antes de ejecutar y vive todo el programa; la inicialización `= 0` ocurre **una sola vez**. Es sensible a la historia: conservaría cualquier cambio entre llamadas. Su alcance es solo `prueba`, pero su tiempo de vida es todo el programa.

**Resultado**: así como está, `prueba()` devuelve **1** en cada llamada, porque `x` vuelve a 0 y `y` nunca se modifica. Si se cambiara `x = x + 1` por `y = y + 1`, cada llamada devolvería 1, 2, 3...: la diferencia se vería en el resultado porque `y` recuerda su valor y `x` no.

### 25. ¿El l-valor de una variable se relaciona con su alcance? Dé ejemplos donde alcance y tiempo de vida no coinciden.

*Agosto 2015, marzo 2016, sin fecha*

**No directamente**: son atributos distintos. El **alcance** es dónde se ve el nombre (propiedad del texto). El **l-valor** es dónde está la variable y cuánto existe (propiedad de la ejecución).

**Ejemplo 1, vive más de lo que se ve**: una `static` local existe todo el programa, pero solo se ve dentro de su función.

```c
void f() { static int c = 0; c++; }   // fuera de f, c sigue viva pero no es visible
```

**Ejemplo 2, viva pero tapada**: una variable de `main` vive toda la ejecución, pero dentro de una función que declara otra con el mismo nombre no es visible (y con alcance estático tampoco se ve en funciones no anidadas que `main` llama).

```c
int x = 1;
void g() { int x = 2; /* acá la x global sigue viva pero no se ve */ }
```

**Ejemplo 3, viva sin nombre ni alcance**: una variable dinámica creada con `new` no tiene nombre ni alcance; vive mientras no se la libere, incluso después de que termina la unidad que la creó.

En las **automáticas** suelen coincidir (se crean y destruyen con la unidad), pero es una coincidencia de implementación, no una regla.

### 26. Alias: definición, ventajas, peligros y si se pueden evitar.

*Sin fecha (también como parte de las preguntas de punteros)*

**Alias**: dos o más nombres que referencian **la misma entidad** en el mismo ambiente. Es lo opuesto a la sobrecarga (un nombre, varias entidades). Se generan con punteros, pasaje por referencia, `EQUIVALENCE` de Fortran o `union` de C.

```c
int x = 0;  int *i = &x;  int *j = &x;
*i = 10;    // x y *j también valen 10
```

- **Ventaja**: compartir datos sin copiarlos (ahorro de tiempo y memoria).
- **Peligros**: programas difíciles de leer, efectos colaterales, errores difíciles de encontrar, dificultad para verificar.
- **¿Se pueden evitar?** En buena medida: sin punteros ni pasaje por referencia, o con lenguajes que los restringen (Java no tiene punteros explícitos). No del todo: dos referencias de Java al mismo objeto también son alias.

## Esquemas de ejecución y memoria

### 27. Compare el esquema de ejecución estático y el basado en pila, y describa sus características fundamentales.

*Mayo 2026*

|  | Estático | Basado en pila |
| --- | --- | --- |
| Memoria | **Fija**: se calcula toda al compilar | **Predecible**: no se conoce al compilar, pero crece y decrece con disciplina LIFO |
| Cuándo se aloca | Todo antes de ejecutar | Al activar cada unidad; se libera al terminar |
| Registros de activación | **Uno fijo por rutina**, en dirección absoluta | **Uno nuevo por activación**, apilado en el tope |
| Recursión | No | Sí |
| Variables locales | En realidad estáticas: sensibles a la historia | Automáticas: nuevas en cada activación |
| Acceso a variables | Dirección absoluta | Desplazamiento respecto de `current` |
| Contenido del RA | Punto de retorno y locales | Además enlace dinámico, valor de retorno, parámetros y, con anidamiento, enlace estático |
| Datos de tamaño variable | No | Sí (semidinámicos) |
| Lenguajes | Fortran, Cobol (C1, C2) | Algol, Pascal, C (C3 en adelante) |

- **Estático**: simple y eficiente (no hay costo de alocación en ejecución), pero rígido: sin recursión ni datos de tamaño variable, y desperdicia memoria porque toda rutina tiene su espacio aunque no esté activa.
- **Basado en pila**: usa memoria solo para las unidades activas, permite recursión y datos cuyo tamaño se conoce al activar la unidad. A cambio, crear y destruir RA y el acceso relativo tienen un costo. Usa `current`, `free` y la cadena dinámica.

### 28. Indique cómo es el manejo de memoria en los esquemas estático, basado en pila y dinámico.

*Septiembre 2015, sin fecha*

|  | Estático | Basado en pila | Dinámico |
| --- | --- | --- | --- |
| Memoria | Fija | Predecible (LIFO) | Impredecible |
| Alocación | Toda antes de ejecutar | Al activar cada unidad | En cualquier momento |
| Dónde | Zona fija | Pila de RA | Heap |
| Recursión | No | Sí | Sí |
| Lenguajes | Fortran, Cobol | Algol, Pascal, C | Lisp, APL, Python |

**Según la clase 5, e**n el **dinámico** (C6) el tipo y el tamaño pueden cambiar en ejecución y los datos se crean cuando se necesitan; por eso no se pueden modelar con una pila. Si además el alcance es dinámico, las referencias no locales se buscan siguiendo la cadena dinámica.

### 29. ¿Qué elementos necesita un esquema basado en pila para controlar la zona de datos?

*Septiembre 2015*

- **current**: base del RA en ejecución. Las locales se acceden como `D[current + offset]`.
- **free**: primera celda libre (tope de la pila); ahí se crea el RA de la próxima llamada.
- **Enlace dinámico** en cada RA: base del RA del llamador. Encadenados forman la **cadena dinámica** y permiten restaurar `current` al terminar.
- **Punto de retorno** en cada RA: dónde seguir en el llamador.
- **Enlace estático** (si hay anidamiento): para llegar a las variables no locales.

Al llamar: se guarda el punto de retorno y el enlace dinámico (= current), y current pasa a valer free. Al volver: free vuelve a current, current vuelve al enlace dinámico y se salta al punto de retorno.

### 30. ¿Qué ventajas tiene el esquema basado en pila respecto del estático?

*Septiembre 2015*

- Permite **recursión** (un RA nuevo por activación).
- **Usa mejor la memoria**: solo ocupan espacio las unidades activas y el espacio se libera al retornar.
- Admite datos cuyo tamaño se conoce recién en ejecución (**semidinámicos**).
- Las locales **no son sensibles a la historia**: cada activación arranca limpia.

### 31. ¿Por qué en el esquema estático no puede haber recursión? ¿Por qué las variables son sensibles a la historia?

*Junio 2015, sin fecha*

- **Sin recursión**: cada rutina tiene **un único RA fijo**, con un solo lugar para su punto de retorno y sus locales. Si se llamara a sí misma, la segunda activación usaría ese mismo RA y **pisaría** el punto de retorno y los valores de la primera: al volver no se sabría a dónde regresar. La recursión necesita un RA nuevo por activación, y la cantidad no se conoce al compilar.
- **Sensibles a la historia**: la memoria de cada variable se asigna antes de ejecutar y **nunca se libera**, así que al volver a llamar una rutina sus locales tienen el valor que quedó en la llamada anterior.

### 32. ¿En un esquema estático puede haber variables automáticas? Justifique.

*Junio 2015, sin fecha*

**No.** En el esquema estático toda la memoria se reserva **antes de ejecutar** y cada rutina tiene un RA fijo. Una variable automática se aloca **al activar** la unidad, se libera **al terminar** y puede tener una instancia por activación: eso exige crear y destruir espacio en ejecución con disciplina LIFO, es decir, una **pila**. En el esquema estático, las locales son en realidad **estáticas**.

### 33. Sea X un lenguaje con esquema estático: qué pasa semánticamente al ejecutar, qué limitaciones tiene el programador y qué variables puede usar.

*Febrero 2016*

**Qué pasa al ejecutar**: antes de empezar ya está todo ubicado. El compilador (y el linkeditor, si hay compilación separada) calcula el tamaño de cada RA y les asigna direcciones **absolutas** fijas: uno para los datos globales y uno por cada rutina. Al ejecutar no se crea ni libera memoria de datos. Una llamada guarda el **punto de retorno** en el RA fijo de la rutina llamada y salta a su código; al terminar, salta a ese punto de retorno. Las variables se acceden por su dirección absoluta.

**Limitaciones para el programador:**

- **No puede usar recursión**, ni directa ni mutua: una segunda activación pisaría el único RA.
- **No puede declarar datos cuyo tamaño se conozca recién en ejecución** (arreglos con límites variables).
- **No puede crear datos dinámicos** (`new`, listas, árboles): no hay heap.
- Las locales **conservan el valor** de la llamada anterior: si no se inicializan, arrastran basura de la ejecución previa.
- Toda la memoria queda reservada todo el tiempo, aunque una rutina no se llame nunca.

**Variables posibles**: solo **estáticas** (globales y locales, todas con tiempo de vida igual al programa) de tamaño fijo, y constantes. No hay automáticas, semidinámicas ni dinámicas. Ejemplos: Fortran y Cobol, o los lenguajes C1 y C2 de la cátedra.

### 34. ¿Qué elementos comparten y cuáles se agregan en el registro de activación basado en pila? ¿Qué se guarda en la pila y dónde se guardan los datos en el esquema dinámico?

*Marzo 2016*

**Comparte con el estático**: el **punto de retorno** y las **variables locales**.

**Se agregan**: **enlace dinámico** (base del RA del llamador; forma la cadena dinámica), **valor de retorno** (si es función), **parámetros** y, con anidamiento, **enlace estático** (base del RA de la unidad que la contiene textualmente). Hacen falta porque puede haber varios RA de la misma rutina y su posición no se conoce al compilar.

**Qué se guarda en la pila**: un RA por cada activación viva, con lo anterior; las variables **automáticas**; los datos **semidinámicos** (descriptor en el RA y datos encima); y los **punteros** locales. Lo que apuntan no va en la pila.

**Dónde en el esquema dinámico y por qué**: en la **heap**. Los datos se crean en momentos impredecibles (con `new` o al asignar, como en Python) y pueden vivir más que la unidad que los creó o cambiar de tamaño. La pila no sirve, porque solo libera en orden LIFO al terminar cada unidad. La heap se administra por separado, liberando a mano o con recolector de basura.

### 35. Justifique la existencia del enlace dinámico. Si el lenguaje usa la cadena estática para las referencias no locales, ¿hace falta el enlace dinámico?

*Sin fecha*

**Por qué existe**: en el esquema basado en pila el RA del llamador no está en una dirección fija (depende de qué llamadas haya habido, y con recursión puede haber varios RA de la misma rutina). Al terminar una unidad hay que **restaurar `current`** para que apunte al RA del llamador y **liberar la pila** hasta ahí. El enlace dinámico guarda justamente esa dirección. Encadenados, forman la **cadena dinámica**, que refleja la secuencia de llamadas.

**¿Hace falta con cadena estática?** **Sí.** Cumplen funciones distintas:

- El **enlace estático** apunta al RA de la unidad que **contiene textualmente** a la actual. Sirve para **encontrar variables no locales** con alcance estático.
- El **enlace dinámico** apunta al RA de la unidad que **llamó**. Sirve para **volver** y desapilar.

No coinciden en general: si `A` contiene a `B` y a `C`, y `B` llama a `C`, el enlace estático de `C` apunta a `A` y el dinámico a `B`. Al terminar `C` hay que volver a `B`, cosa que el enlace estático no sabe. Solo con **alcance dinámico** el enlace dinámico sirve también para buscar las no locales. Ejemplo de la clase 5: A declara b = true y contiene a B y a C; C declara b = false; si se ejecuta A → C → B y B imprime b, con cadena estática sale true (la b de A) y con cadena dinámica sale false (la b de C).

### 36. ¿Cuándo es indispensable que un objeto se guarde en la heap? Dé ejemplos.

*Sin fecha*

Cuando su tiempo de vida o su tamaño **no siguen la disciplina LIFO** de las unidades, y por eso no puede ir en la pila:

- **Debe sobrevivir a la unidad que lo crea**: una función que crea un nodo con `new` y lo devuelve; si estuviera en su RA, desaparecería al retornar y quedaría una referencia suelta.
- **Su cantidad o tamaño se conoce recién en ejecución y cambia**: listas, árboles y grafos que crecen con los datos; un arreglo que se agranda.
- **Lo comparten varias estructuras o unidades sin un dueño claro**: un objeto referenciado desde dos listas.
- **Lenguajes con tipado y tamaño dinámico** (Python, Lisp): una variable puede pasar de un entero a una lista, así que el valor va a la heap y la variable solo lo referencia. En Java, todos los objetos van a la heap.

Como la heap no se libera sola, hace falta liberar a mano (`free`, `dispose`) o un recolector de basura.

### 37. Explique y detalle 3 atributos de las variables que sea necesario conocer para implementar un modelo de ejecución basado en pila, y por qué.

*Junio 2026, agosto 2026*

En un modelo basado en pila, las locales están en el **RA** y se acceden por **desplazamiento** desde `current`. El compilador necesita:

1. **Tipo** → para conocer el **tamaño** de cada variable y así calcular su offset dentro del RA y el tamaño total del RA.
2. **Alcance** → para saber **en qué RA está** al usarla. Si es local, en el RA actual (`D[current + offset]`); si es no local, en el de otra unidad, al que se llega por el **enlace estático** (alcance estático) o por la cadena dinámica (alcance dinámico).
3. **L-valor (tiempo de vida)** → para saber **dónde ubicarla**: una automática va en el RA y nace y muere con la activación; una estática va en una zona fija fuera de la pila; una dinámica va en la heap y en el RA queda solo el puntero.

```
procedure P(n: integer)        // RA de P: | retorno | enl. din. | n | x |
   x: integer;                 //  offsets:     0          1       2   3
   if n > 0 then P(n - 1);     // cada llamada apila un RA con su propia n y x
   x := n;                     // D[current + 3] := D[current + 2]
```

Sin el tipo no se sabe cuánto ocupa; sin el alcance no se sabe en qué RA buscarla; sin el tiempo de vida no se sabe si va en la pila, en una zona fija o en la heap.

### 38. Explique al menos 2 esquemas de liberación implícita de memoria y el motivo de su implementación.

*Junio 2026*

**Motivo**: las variables dinámicas están en la heap. Si las libera el programador, aparecen **referencias sueltas** (se libera algo que otro puntero usa) y **basura** (se pierde el último puntero sin liberar). El **recolector de basura** delega en el sistema la detección de lo inaccesible. Es clave en lenguajes con muchas variables dinámicas (Lisp, Java, Python, PHP); debe ser eficiente y poder correr en paralelo.

**1. Cuenta de referencias (PHP)**: cada objeto tiene un contador de referencias (en PHP, el `zval` con `refcount` e `is_ref`). Sube al agregar una referencia y baja al quitarla; **al llegar a 0 se libera**. Libera enseguida, pero actualizar contadores cuesta y **no detecta ciclos** (dos objetos que se apuntan nunca llegan a 0): PHP tuvo fugas de memoria hasta la versión 5.3.

**2. Generacional (Java)**: divide la heap en generación **joven, vieja y permanente**. La mayoría de los objetos vive poco: los nuevos van a la joven, que se revisa seguido; los que sobreviven varias recolecciones **envejecen** y pasan a la vieja, que se revisa menos. Se eliminan los objetos sin referencias y se **compacta**. Es eficiente y maneja ciclos (busca lo alcanzable desde la pila). Variantes: Serial, Parallel, CMS y G1.

## Compartir datos y parámetros

### 39. Diferencias entre compartir datos por ambiente común y por parámetros. Ventajas, desventajas y cuál es mejor. ¿Cómo se comparte por ambiente común?

*Abril 2016, febrero 2016*

- **Ambiente no local**: las unidades usan variables declaradas fuera de ellas. Puede ser **implícito** (según la regla de alcance: una global de C) o **común explícito** (un área compartida que declara el programador).
  - Ventaja: no hay costo de pasar datos.
  - Desventajas: pérdida de control (cualquiera las modifica), efectos colaterales, errores difíciles de encontrar, variables visibles donde no hace falta.
- **Parámetros**: los datos se pasan explícitamente en cada llamada.
  - Ventajas: datos distintos en cada llamada, flexibilidad y abstracción, protección, legibilidad y modificabilidad (lo compartido está en la interfaz).
  - Desventaja: costo de pasar los datos (por ejemplo, la copia).

**La mejor opción son los parámetros**: lo que se comparte queda explícito y controlado.

**Ambiente común explícito**, ejemplo con `COMMON` de Fortran:

```fortran
      PROGRAM PRINCIPAL
      COMMON /DATOS/ A, B
      A = 1.0
      CALL SUB
      END

      SUBROUTINE SUB
      COMMON /DATOS/ X, Y      ! X e Y son la misma memoria que A y B
      Y = X + 1.0
      END
```

Otros: variables externas de PL/1 y paquetes de Ada (`with Paquete`).

### 40. Explique los tipos de pasaje de parámetros. ¿Cuál es más seguro y cuál inseguro?

*Sin fecha*

| Modo | Conexión | Formas |
| --- | --- | --- |
| IN | Al inicio | Valor, valor constante |
| OUT | Al final | Resultado, resultado de función |
| IN/OUT | Al inicio y al final | Valor-resultado, referencia, nombre |

- **Valor**: se copia el valor del real en el formal (una local); los cambios no afectan al real.
- **Valor constante**: como por valor, pero el formal no se puede modificar (`in` de Ada, `const` de C).
- **Resultado**: el formal es una local sin valor inicial; al terminar se copia al real.
- **Resultado de función**: el valor devuelto reemplaza la invocación.
- **Valor-resultado**: copia al entrar y copia de vuelta al salir.
- **Referencia**: se pasa la dirección del real; todo cambio en el formal afecta al real en el momento.
- **Nombre**: el formal se sustituye por la expresión del real, que se reevalúa en cada uso en el ambiente del llamador (thunks).

**Más seguro: por valor y por valor constante**: la rutina trabaja sobre una copia, así que no hay efectos colaterales ni alias. Su costo es la copia.

**Más inseguros: por referencia y por nombre.** Referencia crea alias y la rutina puede modificar el real sin querer. Nombre depende de cuándo se evalúa la expresión y es difícil de prever (con `a[i]`, si `i` cambia adentro).

### 41. Ventajas y desventajas del pasaje por valor y por resultado.

*Sin fecha*

- **Por valor (IN)**: se copia el real en el formal al invocar.
  - Ventaja: protege al llamador, sin efectos colaterales.
  - Desventaja: tiempo y espacio de la copia (grave con un arreglo grande).
- **Por resultado (OUT)**: el formal es una local sin valor inicial; al terminar se copia al real.
  - Ventaja: el real no se toca durante la ejecución.
  - Desventajas: costo de la copia; hay que inicializar el formal adentro; si se pasa la misma variable dos veces (`p(x, x)`) el resultado depende del orden de las copias.

### 42. Pasaje por referencia y por nombre: diferencias semánticas y en el resultado. Ejemplifique.

*Noviembre 2014, abril 2016, agosto 2016, febrero 2016*

- **Referencia**: al invocar se calcula **una sola vez** la dirección del real y se pasa. Todo uso del formal accede a esa misma posición.
- **Nombre**: el formal se **sustituye textualmente** por la expresión del real, que se **reevalúa en cada uso**, en el ambiente del llamador.

**Diferencia semántica**: en referencia la ligadura con la memoria queda **fija desde la llamada**; en nombre se **difiere** hasta cada uso, y la posición puede cambiar si cambian las variables de la expresión.

**Diferencia en el resultado**: con una variable simple dan lo mismo. Con un elemento de arreglo cuyo índice cambia adentro, dan distinto:

```
a = [10, 20, 30, 40, 50, 60]      m := 4;  B(a[m]);
procedure B(j):   m := m + 1;   j := j + 5;
```

- **Referencia**: `j` es `a[4]` desde la llamada. Aunque `m` pase a 5, se modifica `a[4]`: **40 → 45**.
- **Nombre**: `j` es el texto `a[m]`. Con `m = 5`, se modifica `a[5]`: **50 → 55**, y `a[4]` queda en 40.

La diferencia aparece porque en nombre `a[m]` se evalúa en cada uso y `m` cambió entre la llamada y el uso.

## Tipos

### 43. Defina sistema de tipos y compatibilidad de tipos, y su relación. Ejemplifique.

*Junio 2015, agosto 2016, marzo 2016*

- **Tipo de dato**: conjunto de valores más las operaciones para manipularlos.
- **Sistema de tipos**: conjunto de **reglas** que usa un lenguaje para estructurar y organizar sus tipos, con el objetivo de escribir **programas seguros** (equilibrando seguridad y flexibilidad). Provee mecanismos para definir tipos y asociarlos a las construcciones, y reglas de **equivalencia**, **compatibilidad** e **inferencia**. Se especifica por el tipo y momento de chequeo, las reglas de equivalencia y conversión, las de inferencia y el nivel de polimorfismo.
- **Compatibilidad**: reglas que determinan si el tipo de un objeto es **válido en un contexto** (asignación, parámetro, operando). Un tipo es compatible si es **equivalente** o **se puede convertir**: por **coerción** implícita (*widening* entero → real, sin pérdida; *narrowing* real → entero, con posible pérdida) o por **casting** explícito.

**Relación**: la compatibilidad es **parte** del sistema de tipos. Un sistema estricto tiene reglas restrictivas (Ada casi no hace coerciones: `X : Float := I;` con `I` entero no compila sin `Float(I)`); uno permisivo admite muchas (C convierte libremente: `float f = 3;`, `int i = 3.7;`).

### 44. ¿Tipado estático y fuertemente tipado son lo mismo? Justifique y ejemplifique.

*Junio 2015, agosto 2016*

**No**: son ejes independientes.

- **Tipado estático**: **cuándo** se ligan y chequean los tipos → en compilación (lo opuesto: dinámico).
- **Fuertemente tipado**: **qué tan estricto** es → se detectan **todos** los errores de tipo y no se permite operar con tipos incompatibles (lo opuesto: débil).

|  | Fuerte | Débil |
| --- | --- | --- |
| Estático | Ada, Java | C |
| Dinámico | Python | JavaScript |

- **C**: estático pero débil: compila `int x = 'a' + 3.7;`, aritmética de punteros, `union` sin control.
- **Python**: dinámico pero fuerte: `"3" + 4` lanza `TypeError`.
- **JavaScript**: dinámico y débil: `"3" + 4` da `"34"`.

### 45. Respecto de tipos de datos, ¿qué permiten las reglas de equivalencia? ¿Cuáles conoce? Ejemplos.

*Febrero 2024, mayo 2026*

Permiten decidir **si dos tipos son el mismo**. Junto con las reglas de conversión determinan la **compatibilidad**. Son parte del sistema de tipos.

- **Por nombre**: mismo tipo si se declaran **juntas** o con el **mismo nombre de tipo**. Más estricta y fácil de implementar.
- **Por estructura**: mismo tipo si tienen **la misma estructura** (componentes y orden). Más flexible, más cara, y puede igualar tipos que el programador pensó distintos.

```pascal
type T1 = array[1..10] of integer;
     T2 = array[1..10] of integer;
var  a, c: T1;   b: T2;   d, e: array[1..10] of integer;
```

| Asignación | Por nombre | Por estructura |
| --- | --- | --- |
| `a := c` | Sí (mismo nombre `T1`) | Sí |
| `a := b` | No (`T1` y `T2` son nombres distintos) | Sí |
| `d := e` | Sí (declaradas juntas) | Sí |
| `a := d` | No | Sí |

## Estructuras de control

### 46. Sentencia de asignación en C y diferencias con otros lenguajes.

*Abril 2016, agosto 2016*

La asignación guarda en el **l-valor** de la izquierda el **r-valor** de la derecha. En la mayoría de los lenguajes (Pascal `:=`, Ada, Python) es una **sentencia**. **En C es una expresión con efecto colateral**: modifica la memoria y **devuelve el valor asignado**. Consecuencias:

- **Asignación múltiple** de derecha a izquierda: `a = b = c = 0;`.
- Puede ir donde va una expresión: `if (i = 30)` es válido (asigna 30 y es verdadero). Confundir `=` con `==` es un error típico; en Pascal o Python sería un error de compilación.
- A la izquierda debe haber un l-valor: `++p = *q;` y `(i < j ? z : y) = 4;` dan error porque devuelven r-valores.
- Tiene operadores compuestos: `+=`, `-=`, `++`, `--`.

### 47. ¿Qué es el circuito corto (short circuit)?

*Sin fecha*

Evaluar una expresión lógica de izquierda a derecha **cortando apenas se conoce el resultado**: en `a and b`, si `a` es falso no se evalúa `b`; en `a or b`, si `a` es verdadero no se evalúa `b`. Evita errores: `if (p != NULL && p->valor > 0)` no accede a `p->valor` si `p` es nulo. Se opone al **circuito largo**, que evalúa todo. Cuidado si el segundo operando tiene efectos colaterales: con circuito corto puede no ejecutarse (`a and false and f()` nunca llama a `f()`).

### 48. Explique el uso de `break` en la selección múltiple de C y PHP.

*Junio 2026*

En C el `switch` evalúa la expresión y salta al `case` cuya constante coincida. **Una vez que entra a una rama, sigue ejecutando las siguientes** (*fall-through*) **hasta encontrar un `break`**, que sale del `switch`. Si ninguna coincide, se ejecuta `default` (opcional).

```c
switch (op) {
    case '+': result = a + b; break;   // sin break seguiría con el '-'
    case '-': result = a - b; break;
    default:  result = a * b;
}
```

- Lo normal es poner `break` al final de cada rama.
- Omitirlo a propósito permite que varias etiquetas compartan código: `case 'a': case 'e': case 'i': vocales++; break;`.
- Olvidarlo es un error común que el compilador no detecta.

**PHP** funciona igual: fall-through y `break` para salir. **(bibliografía)** Diferencias: los `case` pueden ser cualquier expresión (incluso strings), la comparación es no estricta (`==`), dentro de un `switch` `continue` actúa como `break`, y `break n` sale de n estructuras anidadas.

**Comparación**: en Pascal y Ada no hay fall-through ni hace falta `break`; Ada además exige cubrir todos los valores o usar `when others`. El `switch` de C es más flexible pero menos seguro.

## Excepciones

### 49. ¿Qué son las excepciones y qué hay que analizar de un lenguaje (o tener en cuenta al diseñar uno) respecto de su manejo? Ejemplifique con un lenguaje.

*Noviembre 2014, agosto 2015 (con CLU o Java), sin fecha*

Una **excepción** es una condición inesperada o inusual que ocurre **durante la ejecución** y **no puede manejarse en el contexto local** (división por cero, índice fuera de rango, desbordamiento). Interrumpe el flujo normal y pasa el control a un **manejador** definido antes, para que el programa se recupere en vez de abortar. Pueden ser **implícitas** (predefinidas) o **explícitas** (del programador).

Un lenguaje debe proveer: definirlas, reconocerlas, lanzarlas y capturarlas, manejarlas y un criterio de continuación. **Qué analizar**, aplicado a **Java** y a **CLU**:

| Aspecto | Java | CLU |
| --- | --- | --- |
| ¿Qué excepciones hay y cómo se definen? | Predefinidas (`ArithmeticException`, `NullPointerException`); propias como clases que heredan de `Exception` (objetos `Throwable`) | Predefinidas como `failure`; propias se declaran en el encabezado del procedimiento: `p = proc() signals (e1, e2)` |
| ¿Cómo se lanzan? | `throw new MiExcepcion();` | `signal e1` (solo dentro de procedimientos) |
| ¿Cómo se definen los manejadores y su ámbito? | `catch (Tipo e)` asociado a un `try`; su ámbito es ese bloque | `<sentencia> except when e1: ... when others: ... end`, asociado a una sentencia simple o compuesta |
| ¿Cómo se liga la excepción con el manejador? | Por tipo: el primer `catch` que coincida (de lo específico a lo general) | Por nombre, en las sentencias del llamador que contienen la llamada |
| ¿A dónde va el control después? | Terminación: sigue después del `try/catch`; `finally` se ejecuta siempre | Terminación: sigue en la sentencia siguiente a la que tiene el manejador |
| ¿Cómo se propagan? | A los `try` externos y luego al método llamador (que declara con `throws`) | Un procedimiento no maneja sus propias excepciones: vuelve al llamador inmediato, que busca estáticamente; se puede relanzar con `resignal` |
| ¿Qué pasa si nadie la maneja? | Llega a `main` y el programa termina con la traza | Se levanta `failure` y termina el programa |

### 50. Plantee una situación en la que convenga que el lenguaje tenga manejo de excepciones. ¿Cómo sería la solución sin excepciones y cómo con ellas? Detalle el manejo del lenguaje elegido.

*Septiembre 2015*

**Situación**: un programa lee un archivo de notas, convierte cada línea a número y calcula el promedio. Puede fallar en muchos puntos: el archivo no existe, una línea no es un número, el archivo está vacío (división por cero).

**Sin manejo de excepciones** (por ejemplo, en C): cada operación devuelve un código de error que hay que chequear a mano, mezclando la lógica normal con la de errores. Si se olvida un chequeo, el programa sigue con datos inválidos o aborta.

```c
FILE *f = fopen("notas.txt", "r");
if (f == NULL) { printf("No existe"); return -1; }
while (fgets(linea, 100, f)) {
    if (sscanf(linea, "%d", &n) != 1) { printf("Dato inválido"); continue; }
    suma += n; cant++;
}
if (cant == 0) { printf("Vacío"); return -1; }
printf("%d", suma / cant);
```

También se puede simular pasando como parámetro la rutina que hace de manejador.

**Con manejo de excepciones** (Python): la lógica normal queda limpia y los errores se tratan aparte, cada uno con su manejador. Si nadie los maneja, el programa no sigue con datos inválidos.

```python
try:
    with open("notas.txt") as f:
        notas = []
        for linea in f:
            try:
                notas.append(int(linea))
            except ValueError:
                print("Dato inválido, se saltea")   # bloque interno: sigue con la próxima línea
    print(sum(notas) / len(notas))
except FileNotFoundError:
    print("No existe el archivo")
except ZeroDivisionError:
    print("El archivo está vacío")
```

**Características de Python**: modelo de **terminación**; se lanza con `raise`; los manejadores son bloques `except Tipo` asociados a un `try` (también `else` y `finally`); al ocurrir una excepción se saltea el resto del `try` y se busca un `except` que coincida; si no hay, se busca **estáticamente** en los `try` que lo contienen y después **dinámicamente** en quien llamó; si nadie la maneja, el programa termina con el mensaje estándar (traceback). Las excepciones son clases y el programador puede definir las suyas.

### 51. Explique el modelo de terminación.

*Sin fecha*

Cuando ocurre una excepción se ejecuta el manejador, pero **no se vuelve al punto donde ocurrió**: **termina el bloque o la unidad** que la levantó y la ejecución sigue **después del manejador** (o en el llamador si se propagó). Es el más usado: Ada, CLU, C++, Java, Python, PHP.

```python
try:
    x = 10 / 0
    print("no se ejecuta")      # se saltea el resto del try
except ZeroDivisionError:
    print("error")
print("sigue acá")              # continúa después del manejador
```

Se opone a la **reasunción** (PL/1), donde se continúa en la instrucción siguiente a la que falló.

### 52. Explique el modelo de reasunción de PL/1. ¿En qué contextos podría usarse?

*Junio 2026*

**Reasunción**: el manejador puede **corregir** la situación y la ejecución **continúa en la instrucción siguiente** a la que provocó la excepción, sin abandonar la unidad.

**En PL/1** (el primer lenguaje con excepciones), se llaman **CONDITIONS**:

- Manejador: `ON CONDITION(nombre) manejador` (una instrucción o un bloque `BEGIN ... END`).
- Lanzar: `SIGNAL CONDITION(nombre)`.
- Predefinidas con manejador por defecto, como `ZERODIVIDE`, que se pueden redefinir.
- **Ligadura dinámica**: los manejadores se **apilan** al ejecutarse los `ON`, y la excepción se liga con el **último** definido. El alcance de un manejador termina con la unidad donde se declaró.

```pli
ON ZERODIVIDE BEGIN;
   PUT LIST('División por cero, uso 0');
   X = 0;
END;
X = A / B;          /* si B = 0 se ejecuta el manejador */
PUT LIST(X);        /* y se sigue acá */
```

**Contextos**: cuando el error es **recuperable** y conviene corregir y seguir: entrada de datos inválida (pedir de nuevo o usar un valor por defecto), desbordamientos numéricos donde sirve un valor límite, fin de archivo como parte normal del funcionamiento, sistemas que no pueden detenerse (control, tiempo real). Desventaja: puede ocultar errores y complica el flujo; por eso casi todos eligieron terminación.

### 53. ¿Cómo simular reasunción en Ada y Python? ¿Cómo es la propagación en ambos?

*Sin fecha*

Ambos usan **terminación**. Para simular reasunción se encierra **solo la instrucción que puede fallar** en un bloque propio: la excepción termina ese bloque interno y la ejecución sigue con lo que viene después.

```ada
begin
   declare
   begin
      X := A / B;                         -- puede fallar
   exception
      when Constraint_Error => X := 0;    -- se corrige
   end;                                   -- termina solo el bloque interno
   Put(X);                                -- la ejecución sigue acá
end;
```

```python
try:
    x = a / b
except ZeroDivisionError:
    x = 0
print(x)                   # continúa

while True:                # variante: reintentar
    try:
        n = int(input()); break
    except ValueError:
        print("Ingrese un número")
```

**Propagación**:

- **Ada (dinámica)**: si la unidad tiene manejador, lo ejecuta y termina. Si no, termina y la excepción se levanta en **quien la llamó**. Si sale del alcance de su nombre queda **anónima** (solo la atrapa `when others`). `raise;` la relanza.
- **Python (estática y después dinámica)**: primero en los `try` que la contienen textualmente; después en la cadena de llamadas; si nadie la maneja, termina con el traceback.

### 54. Mencione y describa con pseudocódigo las formas de propagación de una excepción (al menos 2).

*Agosto 2026*

Si no hay manejador donde ocurrió la excepción, se **propaga**:

**1. Estática**: se busca en los bloques que **contienen textualmente** a la instrucción.

```
procedure P
   try                          // externo
      try                       // interno
         x := a / 0             // ZeroDivision
      catch IndexError ...      // no coincide
   catch ZeroDivision
      print("manejada")         // la encuentra en el bloque que lo contiene
```

Se determina mirando el texto, sin ejecutar. Python empieza así; CLU busca así dentro del llamador.

**2. Dinámica**: la unidad sin manejador **termina** y la excepción se levanta en **quien la llamó**, siguiendo la cadena de llamadas.

```
procedure C:  raise Error          // C no la maneja → termina
procedure B:  C()                  // B tampoco → termina
procedure A:  B()
              exception when Error => print("manejada en A")
```

El manejador depende de quién llamó, que solo se sabe en ejecución. Es el esquema de Ada, y el de C++, Java y Python después de la búsqueda estática. Si ninguno encuentra manejador, el programa termina.

### 55. Tome dos lenguajes con una marcada diferencia en la propagación de errores. Explique cada uno. ¿Cuál es más seguro?

*Febrero 2024, mayo 2026, sin fecha*

**Ada**: terminación y **propagación dinámica**. Se declaran como variables (`MiError : exception;`), se lanzan con `raise` y los manejadores van al final de cada unidad (`exception when MiError => ...; when others => ...`). Si la unidad no tiene manejador, termina y la excepción se levanta en el llamador, y así por la cadena de llamadas; puede quedar anónima.

```ada
procedure C is begin raise MiError; end C;        -- termina y se levanta en B
procedure B is begin C; end B;                    -- termina y se levanta en A
procedure A is begin B;
exception when MiError => Put("manejada en A"); end A;
```

**CLU**: terminación; **quien lanza no maneja**. Solo los procedimientos lanzan, y deben **declararlas en el encabezado** (`signals (negativo)`). Al lanzar, el procedimiento termina y vuelve al **llamador inmediato**, que busca **estáticamente** en las sentencias que contienen la llamada. Si no hay manejador, **no sigue subiendo**: se levanta `failure`. Para pasarla un nivel más se usa `resignal`.

```
p = proc(x: int) signals (negativo)
    if x < 0 then signal negativo end      % p termina
end p
p(n) except when negativo: n := 0 end      % la maneja el llamador
```

|  | Ada | CLU |
| --- | --- | --- |
| Quién maneja | La propia unidad puede | Nunca quien la lanza; siempre el llamador |
| Propagación | Dinámica por toda la cadena | Un nivel; dentro del llamador, estática |
| Declaración en la interfaz | No | Obligatoria (`signals`) |
| Si nadie la maneja | Sube hasta el principal; puede quedar anónima | `failure` |

**Más seguro: CLU.** Las excepciones están **declaradas en la interfaz**, así que el llamador sabe qué tiene que manejar (la misma idea que `throws` de Java). La propagación es **acotada y explícita**: no viaja sin control ni queda anónima. Ada es más flexible, pero una excepción puede aparecer lejos de su origen en una unidad que no la esperaba. (Otra comparación válida: PL/1 con reasunción y ligadura al último manejador vs. Ada.)

## Paradigmas

### 56. Paradigma lógico: indique sus características.

*Noviembre 2014, febrero 2024*

- **Es declarativo**: el programa describe **qué** se sabe del problema, no los pasos para resolverlo. Es una serie de **aserciones lógicas**.
- **El conocimiento se representa con hechos y reglas** (cláusulas de Horn), y se **consulta** con queries. El lenguaje más usado es **Prolog**.
- **Elementos**:
  - **Variables**: empiezan con mayúscula y representan elementos indeterminados (`humano(X)`). No son celdas de memoria: son incógnitas que se ligan al resolver.
  - **Constantes**: átomos en minúscula o números (`humano(juan)`).
  - **Términos compuestos**: un functor con argumentos (`tamaño(4, 5)`); la **aridad** es la cantidad de argumentos; sin variables es una **estructura**.
  - **Listas**: `[]` vacía, `[X|Y]` con cabeza X y cola Y.
- **Cláusulas**:
  - **Hecho**: una verdad o relación: `padre(juan, pedro).`
  - **Regla**: `conclusión :- condiciones.` (`:-` es “si”, la coma es AND): `abuelo(X, Z) :- padre(X, Y), padre(Y, Z).`
  - **Consulta**: `?- abuelo(juan, Quien).`
- **Ejecución por deducción**: el motor intenta **demostrar** la consulta a partir de los hechos y reglas; si un camino falla, retrocede y prueba otro (**backtracking**). La respuesta es YES/NO y los valores de las variables que la hacen verdadera.
- **Control implícito**: no hay secuencia, selección ni iteración explícitas; la recursión reemplaza los ciclos.
- **Relaciones en varias direcciones**: `padre(X, pedro)` busca el padre y `padre(juan, Y)` los hijos, con el mismo predicado.
- **Dominios**: inteligencia artificial, sistemas expertos, procesamiento de lenguaje natural, bases de conocimiento.

```prolog
longitud([], 0).
longitud([X|Y], N) :- longitud(Y, M), N = M + 1.
?- longitud([rojo, verde, azul], X).    % X = 3
```

### 57. Dé al menos 3 diferencias entre el paradigma lógico y el imperativo.

*Agosto 2015*

|  | Imperativo | Lógico |
| --- | --- | --- |
| Programa | Secuencia de sentencias que modifican el estado | Conjunto de hechos y reglas |
| Enfoque | **Cómo** resolver (los pasos) | **Qué** se sabe; el motor busca la respuesta |
| Variables | Celdas de memoria modificables por asignación | Incógnitas que se ligan por unificación; no se modifican |
| Control | Explícito: secuencia, selección, iteración | Implícito: búsqueda y backtracking |
| Ejecución | Cambios de estado | Deducción para responder una consulta |

En imperativo habría que programar cómo recorrer los datos y comparar; en lógico solo se declaran las relaciones (`abuelo(X, Z) :- padre(X, Y), padre(Y, Z).`).

### 58. Compare el paradigma funcional con el imperativo.

*Junio 2015, agosto 2016*

|  | Imperativo | Funcional |
| --- | --- | --- |
| Programa | Secuencia de sentencias | Definiciones de funciones; se evalúan expresiones |
| Enfoque | Cómo (pasos) | Qué (el valor de una expresión) |
| Variable | Celda de memoria que cambia | Variable matemática: un valor fijo |
| Ejecución | Cambios de estado | Reducción de expresiones a su forma canónica |
| Control | Secuencia, selección, iteración | Composición y recursión |
| Efectos colaterales | Sí | No: transparencia referencial |
| Funciones | En general no son valores | Valores de primera clase |
| Eficiencia | Mayor (cerca de Von Neumann) | Menor |

```c
int fact(int n) { int r = 1; for (int i = 2; i <= n; i++) r *= i; return r; }   // imperativo
```

```haskell
fact 0 = 1
fact n = n * fact (n - 1)        -- funcional
```

### 59. Compare el paradigma lógico con el funcional. Al menos 3 diferencias.

*Septiembre 2015*

Ambos son **declarativos** y sin efectos colaterales, pero:

1. **Base**: el funcional usa **funciones**; el lógico, **relaciones** (predicados) en forma de hechos y reglas.
2. **Ejecución**: el funcional **reduce** expresiones hasta un valor; el lógico **deduce**: busca demostrar la consulta con backtracking.
3. **Dirección**: una función va de entrada a salida y da **un valor**; un predicado se usa **en varias direcciones** y puede dar **varias respuestas** (`padre(X, pedro)` y `padre(juan, Y)`).
4. **Variables**: en el funcional representan un valor; en el lógico, una incógnita que se liga por unificación.
5. **Resultado**: en el funcional, un valor; en el lógico, sí/no y los valores que hacen verdadera la consulta.

### 60. Características y elementos del paradigma funcional. Transparencia referencial y currificación.

*Mayo 2026, febrero 2016*

**Características**: el programa es un conjunto de **definiciones de funciones** y ejecutarlo es **evaluar expresiones**. Semántica **basada en valores**, **transparencia referencial** (sin efectos colaterales ni asignación), **funciones de primera clase**, **composición** como forma de combinar y manejo **automático de memoria**. Ventajas: vista uniforme de programa y función, sin efectos colaterales. Desventaja: ineficiencia.

**Elementos:**

- **Función**: `f: A → B`. Importa el valor, no la definición: `doble x = x + x` y `doble' x = 2 * x` son la misma función.
- **Script**: lista de definiciones que se evalúan (`?cuadrado (3 + 4)` → 49).
- **Expresión**: la noción central; *una expresión es su valor*.
- **Variable**: matemática, representa un valor.
- **Reducción**: se simplifica hasta la **forma canónica**; lo que no se reduce (`1/0`) vale **bottom**. **Orden aplicativo** (evalúa primero los argumentos) o **normal / lazy** (evalúa solo lo necesario, una sola vez).
- **Tipos**: básicos (`num`, `bool`, `char`) y derivados (pares, funciones); declarados o **inferidos**; **polimórficos** (`id x = x` tiene tipo `β → β`).
- **Cálculo lambda**: modelo formal (`λx. x + 1`).

**Transparencia referencial**: una expresión **siempre da el mismo valor**, que depende solo de sus subexpresiones; dos expresiones iguales valen lo mismo en cualquier lugar. Se puede reemplazar una expresión por su valor sin cambiar el programa, porque no hay efectos colaterales.

**Currificación**: reemplazar una función con un argumento estructurado por una que recibe los argumentos **de a uno** y devuelve otra función.

```
suma  (x, y) = x + y        -- (num, num) → num
suma' x y    = x + y        -- num → (num → num)
suma' 3                     -- una función que suma 3
```

Permite la **aplicación parcial**.

### 61. Explique la filosofía de la orientación a objetos. ¿Qué elementos se pueden simular en un lenguaje imperativo y cuáles no?

*Abril 2016*

**Filosofía**: *un programa es un conjunto de objetos que interactúan enviándose mensajes*.

- **Objeto**: estado interno y comportamiento; equivale a un dato abstracto.
- **Mensaje**: pedido para que otro objeto ejecute un método; todo el procesamiento se activa así.
- **Clase**: tipo definido por el usuario con estructura, comportamiento y **ocultamiento** (primer nivel de abstracción). Cada objeto es una **instancia**.
- **Herencia**: jerarquías de sub y superclases (segundo nivel de abstracción).
- **Polimorfismo** y **binding dinámico**: el método que responde se decide en ejecución.

**Se puede simular**: el **encapsulamiento y la abstracción de datos** con registros más rutinas, módulos o TAD (`struct` + funciones en C, paquetes en Ada), y en parte el **ocultamiento** (archivos separados, `static` en C, parte privada de un paquete Ada).

**No se puede simular naturalmente**:

- **Herencia**: no hay mecanismo para que un tipo herede estructura y comportamiento de otro y lo extienda; habría que duplicar código o anidar registros a mano.
- **Polimorfismo con binding dinámico**: el lenguaje tendría que decidir en ejecución qué método corresponde. Se puede imitar con punteros a funciones, pero sin soporte del lenguaje ni chequeo de tipos.

### 62. ¿Qué es un paradigma? Diferencias conceptuales entre orientación a objetos y orientación a aspectos.

*Agosto 2026*

**Paradigma**: estilo de desarrollo de programas; un modelo para resolver problemas que determina cómo se estructura un programa (sentencias, funciones, hechos y reglas, objetos). Un lenguaje puede estar en uno o varios.

- **Orientado a objetos**: objetos que interactúan por mensajes. Modulariza por **clase**: agrupa los datos y el comportamiento de una entidad, con ocultamiento, herencia y polimorfismo.
- **Orientado a aspectos**: busca dividir el programa en **módulos independientes**, cada uno con una responsabilidad bien definida. **(bibliografía)** Ataca las **incumbencias transversales** (logging, seguridad, transacciones, control de errores), que en objetos quedan **dispersas** en muchas clases y **mezcladas** con su lógica. Las separa en un **aspecto** que define **qué** ejecutar (*advice*) y **dónde** (*pointcuts*, que eligen *join points* como llamadas a métodos); el **tejido** (*weaving*) lo inserta.

|  | Objetos | Aspectos |
| --- | --- | --- |
| Unidad de modularización | Clase / objeto | Aspecto |
| Organiza según | Las entidades del problema | Las incumbencias transversales |
| Problema que resuelve | Abstracción y reuso de entidades | Código repetido y disperso en muchas clases |
| Relación | Paradigma base | **Complementa** a objetos (AspectJ sobre Java) |

### 63. Si tuviera que resolver un problema, ¿qué lenguaje elegiría y por qué? Use los conceptos de la materia.

*Agosto 2015*

No hay una respuesta única: se evalúa con los **criterios de la materia** y se justifica según el problema. Estructura sugerida para la respuesta:

1. **Describir el problema** y qué necesita (por ejemplo: un sistema de control de un tren, que no puede fallar).
2. **Elegir el lenguaje** y justificar con conceptos:
   - **Confiabilidad y sistema de tipos**: Ada es **fuertemente tipado y estático**, con equivalencia por nombre y pocas coerciones, así que detecta los errores de tipo al compilar.
   - **Manejo de excepciones**: Ada tiene excepciones predefinidas (`Constraint_Error`) y propias; se pueden manejar en cada unidad.
   - **Selección segura**: el `case` de Ada exige cubrir todos los valores.
   - **Parámetros**: modos `in`, `out`, `in out` explícitos; las funciones solo aceptan `in`, lo que evita efectos colaterales.
   - **Abstracción y ocultamiento**: paquetes con parte privada (TAD) y unidades genéricas.
   - **Eficiencia**: es compilado y usa pila.
3. **Mencionar lo que se resigna**: menos flexibilidad y desarrollo más lento que un lenguaje de scripting.

Contraejemplo para mostrar criterio: para un script que une programas y procesa textos convendría **Python**, por su desarrollo rápido, tipado dinámico pero fuerte, tipos de alto nivel (listas, diccionarios), recolector de basura y excepciones; se resigna eficiencia y chequeo en compilación.
