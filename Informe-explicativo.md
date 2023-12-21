Para la realización de los test unitarios, como primer paso hemos definido las **clases de equivalencia** para los tres parámetros de entrada del método `CalcularFuerzaGravitatoria()`: 
- Para **masa1** y **masa2** los intervalos son (-∞, 0), [0, 1,898 × 10^9] y (1,898 × 10^9, +∞)  

- Para **distancia**, (-∞, 0), [0, 120.000], (120.000, +∞)

Después de haber definido estas clases, procedemos a seleccionar diferentes valores de prueba, primeramente utilizamos los **valores límite de variante ligera** tomando el valor *0* y *1,898 × 10^9* para **masa1** y **masa2**, y *0* y *120.000* para **distancia**. Posteriormente seleccionamos los **valores límite de variante pesada**, los cuáles son un valor arriba y uno abajo de todos los anteriores comentados.

Por último, aplicamos la **conjetura de errores** para identificar posibles fallos. De manera consciente, seleccionamos valores que estimamos propensos a producir algún tipo de error, *2^63 +1*,  *2^-63 -1*,  *1,898 × 10^14*, estos valores sabemos que darán error debido a que es el máximo número que admite una variable de tipo **double**.

