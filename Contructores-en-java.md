## Nombre: Jhonathan Ramirez
## Fecha : 23/10/2017
### Desarrollo
# Contructores en java
## Definición de Contructores en java
El constructor de una clase es un método estándar para inicializar los objetos de esa clase. Es una función que se       ejecuta siempre al crear un objeto.

Los constructores de una clase tienen siempre el nombre de la clase y no tiene ningún valor devuelto (ni siquiera void). Si el usuario no declara un constructor el sistema (En este caso Java) siempre crea un constructor por defecto sin argumentos. En el momento en el que el usuario define un constructor el constructor del sistema se elimina y es sustituido por el, o los, constructores definidos (al tratarse de un método más el constructor puede sobrecargarse).

Para inicializar un objeto basta con llamar a su constructor después de la palabra reservada new y asignarlo a una referencia declarada previamente. Un constructor es un método que se ejecuta cada vez que se crea un objeto, el propósito de este procedimiento es el de inicializar los datos del objeto. El nombre del constructor siempre es igual al nombre de la clase.

Se invoca automáticamente cuando new crea un objeto de esa clase.

Los constructores se declaran en el momento de definir la clase. Un constructor puede llamar a otro definido por medio de la palabra this

