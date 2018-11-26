# Estructuras de datos
# Listas doblemente enlazadas

una lista doblemente enlazada, es una estructura de datos que consiste en un conjunto de nodos enlazados secuencialmente. Cada nodo contiene dos campos o enlaces, que son referencias al nodo siguiente y al anterior en la secuencia de nodos y el espacio para almacenar el dato. Un enlace al nodo anterior y un enlace al nodo siguiente. El ultimo nodo apuntan a un tipo de nodo que marca el final de la lista, normalmente un nodo centinela o puntero nulo, para facilitar el recorrido de la lista. El doble enlace de los nodos permite recorrer la lista en cualquier dirección. Mientras que agregar o eliminar un nodo en una lista doblemente enlazada requiere cambiar más enlaces que en estas mismas operaciones en una lista enlazada simple por lo que la vuelve un poco más compleja.

# Singleton

El patrón Singleton o instancia única es un patrón de diseño que permite restringir la creación de objetos pertenecientes a una clase o el valor de un tipo a un único objeto. Su intención consiste en garantizar que una clase solo tenga una instancia y proporcionar un punto de acceso global a ella. El patrón singleton se implementa creando en nuestra clase un método que crea una instancia del objeto solo si todavía no existe alguna. Para asegurar que la clase no puede ser instanciada nuevamente se regula el alcance del constructor (con modificadores de acceso como protegido o privado).

# Algoritmos 

# RAID 5

Raid 5 utiliza con tres o más discos sólidos, en los cuales se van guardando los datos (divididos en bloques) de formar alternativa en los discos, con el fin de prevenir un error en uno de los discos y así los datos se salven gracias, a que se almaceno los demás datos en otros discos. La distribución de los datos se realiza por medio de una “distribución de paridad”, el raid genera un bloque de paridad, el cual nos permite reconstruir la información; a diferencia de otros sistemas Raid 5 no almacén todos los bloques de paridad en un solo disco, este lo distribuye entre todos los discos.
La paridad es calcula matemáticamente con los bloques de los discos utilizados, la paridad toma bloques de forma escalonada (“Bloque de paridad distribuida”), cuando los datos de un bloque son modificas se recalcula la paridad (con el fin de prevenir errores).
Raid 5 cuenta con un sistema de prevención de errores, detectando si un disco “muere”, para advertir al SO que uno de sus discos debe ser remplazado, el sistema seguirá trabajando sin problemas, pero bajar su rendimiento, hasta realizar el intercambio de discos, con la excepción que si dos de sus discos fallan puede provocar el “fin” de todos los datos.

![](http://www.ingens-networks.com/image.php?picture=2012%2f4%2fRaid5.png)
