Issue 1: Remove Setting method 


Se encontró en varios métodos, la creación de constructores por defecto seguidos de un setter para llenar los valores. 

Refactorización 

Para refactorizarlo se debería borrar la innecesaria llamada al set después de la instanciación de la clase y ese método set dejarlo en el constructor: 

 