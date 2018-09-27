//Se ingresa en el parámetro el id de la caja que deseas eliminar

CALL sp_cajas_eliminar(2);


//Se ingresa en el paramento el id de la caja que deseas buscar

CALL sp_cajas_existe(1);

//Si ingresas en el parámetro "0" se ordenaran por modo ascendente según su id

//Si ingresas en el parámetro "1" se ordenaran por modo descendente según su id

//Si ingresas en el parámetro "2" se ordenaran por modo ascendente según su cantidad

//Si ingresas en el parámetro "3" se ordenaran por modo descendente  según su cantidad

Call sp_cajas_lista(1);

// El primer parámetro es para modificar el id

// El segundo parámetro es para modificar la cantidad

// El tercero parámetro es para modificar el estado (1=cerrado, 2 =abierto)

// El cuarto parámetro es para modificar la hora de apertura

// El quinto parámetro es para modificar la hora de cierre

CALL sp_cajas_modificar(0 ,'1200', 1 , '8:00', '20:00');

// El primer parámetro es para modificar la cantidad

// El segundo parámetro es para modificar el estado (1=cerrado, 2 =abierto)

// El tercero parámetro es para modificar la hora de apertura

// El cuarto parámetro es para modificar la hora de cierre

CALL sp_cajas_nuevo('1200', 1 , '8:00', '20:00');