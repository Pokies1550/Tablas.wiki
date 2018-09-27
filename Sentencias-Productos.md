_/*En el parámetro se ingresa el id del producto que deseas eliminar*/_

**CALL sp_productos_eliminar(2);**

_/*En el parametro se ingresa el id del producto que deseas buscar*/_

**CALL sp_productos_existe(1);**

_/*En el parámetro se ingresa el "1" para ordenar los productos según su id de forma ascendente_

_En el parámetro se ingresa el "2" para ordenar los productos según su id de forma descendente_

_En el parámetro se ingresa el "3" para ordenar los productos según su nombre de forma ascendente_

_En el parámetro se ingresa el "4" para ordenar los productos según su nombre de forma descendente_

_En el parámetro se ingresa el "5" para ordenar los productos según su costo de forma ascendente_

_En el parámetro se ingresa el "6" para ordenar los productos según su costo de forma descendente_

_En el parámetro se ingresa el "7" para ordenar los productos según su precio de lista de forma ascendente_

_En el parámetro se ingresa el "8" para ordenar los productos según su precio de lista de forma descendente*/_

**Call sp_productos_lista(1);**

_/*En el primero parámetro se ingresa el nuevo id que deseas que tenga el producto_

_En el segundo parámetro se ingresa el nuevo código de barras que deseas que tenga el producto_

_En el tercero parámetro se ingresa el nuevo precio que deseas que tenga el producto_

_En el cuarto parámetro se ingresa el nuevo ultima entrada que deseas que tenga el producto_

_En el quinto parámetro se ingresa el nuevo stock que deseas que tenga el producto_

_En el quinto parámetro se ingresa la nueva categoría que deseas que pertenezca el producto*/_

**CALL sp_productos_modificar(0 ,'001110', '10.00' , '8:00', '25', 'bebidas');**

_/*En el primer parámetro se ingresa el código de barras que deseas que tenga el producto_

_En el segundo parámetro se ingresa el precio que deseas que tenga el producto_

_En el tercero parámetro se ingresa el ultima entrada que deseas que tenga el producto_

_En el cuarto parámetro se ingresa el stock que deseas que tenga el producto_

_En el quinto parámetro se ingresa la categoría que deseas que pertenezca el producto*/_

**CALL sp_productos_nuevo('001110', '10.00' , '8:00', '25', 'bebidas');**