Issue3: Extract Superclass 
Se tiene un conjunto de clases las cuales comparten atributos como valores, tipo y demás. Creo que esto debería manejarse en una clase superior la cual guarde los valores en común que se tienen, además se tienen nombres los cuales se dan a entender que son clases complementarias cuando no son así, se debería cambiar el nombre de las clases.

Refactoring:
Al final se busca tener algo así, donde cada clase necesaria reutilice la clase padre donde se comparten los atributos. 