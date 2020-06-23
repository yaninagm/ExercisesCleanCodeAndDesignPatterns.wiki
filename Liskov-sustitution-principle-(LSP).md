
`"Subclases should be substitutable for their base classes"`
 
 La clase derivada debe poder sutituirse por su clase base. Esto quiere decir que un usuario de una clase base deberia 
 seguir funcionando si se le pasa una clasa derivada de la clase base.
 
 
 #### Ejercicio LSP
 
 Cree rectangulos y cuadrados, teniendo en cuenta que los cuadrados tienen sus lados iguales o su altura igual a su anchura.
 
 Luego demuestre que el calculo del area para cada objeto de cada tipo da el resultado esperado.
 
 Si violas este principio, da como resultado un codigo incorrecto en la herencia.
 
 ###### Solución usando malas prácticas
 
El método getArea() funciona correctamente para los objetos rectangulos pero no para los cuadrados.

Eso es porque hay funciones que no se limitan a hacer lo que deberían hacer. Ej: getWeidth()  

[Codigo de ejemplo con buenas prácticas](https://github.com/yaninagm/ExercisesCleanCodeAndDesignPatterns/blob/master/src/main/java/com/example/demo/LiskovSustitutionPrinciple/goodPractice)
 

 ###### Solución usando buenas prácticas
 
El primer punto a tner en cuenta es que no es necesario una clase cuadrado, solo deberías definir 
si un rectangular es un cuadrado  o no a través de un metodo que lo indique.

Para construir explicitamente un cuadrado o un rectangulo, usaremos el patrón fabrica

[Codigo de ejemplo con buenas prácticas](https://github.com/yaninagm/ExercisesCleanCodeAndDesignPatterns/blob/master/src/main/java/com/example/demo/LiskovSustitutionPrinciple/goodPractice)
