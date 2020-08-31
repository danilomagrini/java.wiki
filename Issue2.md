Issue2: Remove middle man

En la clase “Payment Request” se está teniendo una validación extra en un método extra para setear un setter, dado que este método no es estático esta función del medio es innecesaria y se está solo creando un método aún más innecesario.

Refactorización:
Eliminar este método y solamente dejar el setter de la variable costo. 

