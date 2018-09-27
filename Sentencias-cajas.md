_/*Se ingresa en el parámetro el id de la caja que deseas eliminar*/_

**CALL sp_cajas_eliminar(2);**

_/*Se ingresa en el paramento el id de la caja que deseas buscar*/_

**CALL sp_cajas_existe(1);**

_/*Si ingresas en el parámetro "0" se ordenaran por modo ascendente según su id_

_Si ingresas en el parámetro "1" se ordenaran por modo descendente según su id_

_Si ingresas en el parámetro "2" se ordenaran por modo ascendente según su cantidad_

_Si ingresas en el parámetro "3" se ordenaran por modo descendente  según su cantidad*/_

**Call sp_cajas_lista(1);**

_/* El primer parámetro es para modificar el id_

_El segundo parámetro es para modificar la cantidad_

_El tercero parámetro es para modificar el estado (1=cerrado, 2 =abierto)_

_El cuarto parámetro es para modificar la hora de apertura_

_El quinto parámetro es para modificar la hora de cierre*/_

**CALL sp_cajas_modificar(0 ,'1200', 1 , '8:00', '20:00');**

_/* El primer parámetro es para modificar la cantidad_

_El segundo parámetro es para modificar el estado (1=cerrado, 2 =abierto)_

_El tercero parámetro es para modificar la hora de apertura_

_El cuarto parámetro es para modificar la hora de cierre */ _

**CALL sp_cajas_nuevo('1200', 1 , '8:00', '20:00');**