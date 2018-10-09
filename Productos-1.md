**Requerimiento 1**


![Pantalla para agregar producto](https://github.com/Pokies1550/Tablas/blob/master/imagenes/PrAgregar.JPG?raw=true)



Descripción.
En la parte para agregar productos de nuestro proyecto se va a utilizar este método para poder ingresar un producto primero se deberá de empezar por ingresar el código de barras del producto, una ves encontrado el código de barras el cliente tendrá la opción de agregar y de manera automática debe de mostrar los siguientes datos que son el precio, el ultimo registro que en este caso se considera como el stock y la categoría final como ultimo campo a llenar


Sentencia.

/
CALL sp_productos_nuevo('001110', '10.00' , '8:00', '25', 'bebidas');
/

**Requerimiento 2**


![Pantalla para buscar producto](https://github.com/Pokies1550/Tablas/blob/master/imagenes/PrBuscar.JPG?raw=true)



Descripción.
En la parte de buscar producto este el método que se va a utilizar y la forma en como se va a buscar el producto y lo único que diferencia esta pantalla de buscar a la de agregar es de que aquí solo estarás pidiendo la parte del código del producto para buscar el producto ya que en ocasiones el código de barra no suele ser detectado o no esta registrado y para esto mas que nada es para lo que se requiere el método para buscar el producto.


Sentencia.


CALL sp_productos_existe(1);


**Requerimiento 3**


![Pantalla para eliminar producto](https://github.com/Pokies1550/Tablas/blob/master/imagenes/PrEliminar.JPG)



Descripción.
Para la parte de eliminar producto lo que único que diferencia a esta pantalla de las demás es de que en esta pantalla primero buscas el producto por el numero de barra y una ves encontrado el producto se elimina de tu inventario de productos.


Sentencia.

/
CALL sp_productos_eliminar(2);
/


**Requerimiento 4**



![Pantalla para modificar el producto](https://github.com/Pokies1550/Tablas/blob/master/imagenes/PrModificar.JPG?raw=true)



Descripción.
En este método mas de modificar productos se muestra la parte de si el producto aun esta dentro del inventario y si esta se modifica como por decir si el producto cambio de precio y si aun esta activo se va a la parte de activo y se modifica por decir el nombre o precio del producto en este caso.

Sentencia.

/
CALL sp_productos_nuevo('001110', '10.00' , '8:00', '25', 'bebidas');

/

**Requerimiento 5**


![Pantalla para mostrar los productos](https://github.com/Pokies1550/Tablas/blob/master/imagenes/PrMostrar.JPG?raw=true)

Descripción. 
Esta es la pantalla solo para mostrar los productos dentro de la tabla que se desplegara al momento de mostrar los movimientos ya mencionados anteriormente.

Sentencia.

/

Call sp_productos_lista(1);

/