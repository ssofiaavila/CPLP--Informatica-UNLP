# Final agosto 2016
1. Estructuras de control. Sentencias de asignación. Diferencias del lenguaje C con el resto.
2. - Mencionar al menos dos características que debe traer la sintaxis de un lenguaje de programación.
- Definir sintaxis abstracta, concreta y pragmática. Ejemplificar.
- Diferencias entre semántica estática y dinámica.
3. - Diferencias semánticas y de resultado entre dos variables en un fragmento de código C.
```
    int prueba(){
        int x= 0;
        static int y= 0;
        x= x + 1;
        return (x+y);
    }
    main(){
        //Sentencias
    }
```
- Punteros: ¿a qué tipo de variables según su tiempo de vida pertenecen (estáticas, automáticas, semidinámicas, dinámicas)? Tiempo de vida de las variables punteros. Mencionar problemas en el uso de punteros además de generar alias.
4. - Definición de sistema de tipos.
- Lenguajes fuertemente tipados, definición.
5. Diferencias entre pasaje de parámetros por referencia y por nombre. Ejemplificar y justificar.
6. Paradigmas. Diferencias entre los lenguajes funcionales e imperativos.