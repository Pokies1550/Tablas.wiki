//En el parámetro se ingresa el id del producto que deseas eliminar

CALL sp_productos_eliminar(2);

//En el parametro se ingresa el id del producto que deseas buscar

CALL sp_productos_existe(1);

//En el parámetro se ingresa el "1" para ordenar los productos según su id de forma ascendente

//En el parámetro se ingresa el "2" para ordenar los productos según su id de forma descendente

//En el parámetro se ingresa el "3" para ordenar los productos según su nombre de forma ascendente

//En el parámetro se ingresa el "4" para ordenar los productos según su nombre de forma descendente

//En el parámetro se ingresa el "5" para ordenar los productos según su costo de forma ascendente

//En el parámetro se ingresa el "6" para ordenar los productos según su costo de forma descendente

//En el parámetro se ingresa el "7" para ordenar los productos según su precio de lista de forma ascendente

//En el parámetro se ingresa el "8" para ordenar los productos según su precio de lista de forma descendente

Call sp_productos_lista(1);

//En el primero parámetro se ingresa el nuevo id que deseas que tenga el producto

//En el segundo parámetro se ingresa el nuevo código de barras que deseas que tenga el producto

//En el tercero parámetro se ingresa el nuevo precio que deseas que tenga el producto

//En el cuarto parámetro se ingresa el nuevo ultima entrada que deseas que tenga el producto

//En el quinto parámetro se ingresa el nuevo stock que deseas que tenga el producto

//En el quinto parámetro se ingresa la nueva categoría que deseas que pertenezca el producto

CALL sp_productos_modificar(0 ,'001110', '10.00' , '8:00', '25', 'bebidas');

//En el primer parámetro se ingresa el código de barras que deseas que tenga el producto

//En el segundo parámetro se ingresa el precio que deseas que tenga el producto

//En el tercero parámetro se ingresa el ultima entrada que deseas que tenga el producto

//En el cuarto parámetro se ingresa el stock que deseas que tenga el producto

//En el quinto parámetro se ingresa la categoría que deseas que pertenezca el producto

CALL sp_productos_nuevo('001110', '10.00' , '8:00', '25', 'bebidas');