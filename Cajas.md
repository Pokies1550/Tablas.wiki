****Requerimientos****

![Agregar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/CjAgregar.JPG?raw=true)

(Figura 1)

****Descripción****

Pantalla donde se guarda toda información referente al movimiento de la caja, se muestra 

1. Idcaja
1. Cantidad
1. Estado
1. Apertura
1. Cierre

Como se muestra en la figura 1


****Sentencia****

CALL sp_cajas_nuevo('1200',1,'8:00','20:00');

1. Anexar cantidad: 1200. 
1. Estado: 1 (1=Cerrado, 2=abierto).
1. Hora entrada a la caja: 8:00.
1. Hora salida de la caja: 20:00.

****Buscar****


![Buscar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/CjBuscar.JPG?raw=true)

**Descripción**

Si se desea buscar el movimiento que se hizo tal dia en especifico, de cualquier caja se buscara mediante su Id.


**Sentencia**

Se ingresa en el parámetro el Id de la caja que desea buscar, en este ejemplo el parámetro es 1 por que se desea hacer cambios de la caja numero 1.

CALL sp_cajas_existe(1)

**Modificar**

![Modificar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/CjModificar.JPG?raw=true)

**Descripción**

En esta ventana se realizan cambios de la caja, para hacer estos cambios se hacen a través de su Id, se elige el botón buscar y posteriormente se corrige el campo.

 El botón modificar registra los cambios.

**Sentencia**

CALL sp_cajas_modificar(0,'1200', 1, '8:00', '20:00');


Modificar el id: 0


Primer parámetro modificar cantidad:1200

Segundo parámetro modificar estado (1=cerrado, 2=abierto)

Tercer parámetro modificar hora de apertura: 8:00

Cuarto parámetro modificar hora de cierre: 20:00 



