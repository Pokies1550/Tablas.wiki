****Requerimientos****

![Usagregar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/UsAgregar.JPG?raw=true)

Figura (1)

**Descripción**

Pantalla donde se registra el empleado con los siguientes datos: Id, Username, Nombre, Password, Rol.

El botón 

**Sentencia**

CALL sp_usuario_nuevo('Yahelito', 'Yahel Gerardo','hola123', 2, 'muysecreto');

Id: 'Yahelito'

Username: 'Yahel Gerardo'

Nombre: 'Hola123'

Password: '2'

Rol: 'muysecreto'


**Modificar Usuario**


![UsModificar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/UsModificar.JPG?raw=true)

**Descripción**

Pantalla donde se pueden hacer cambios de: Nombre de usuario, Nombre, Contraseña y Rol.

Para generar el cambio, se ingresa Id, presionas el botón buscar para hacer cambios necesarios.

El botón **Aceptar** guarda los cambios ya realizados. 

Para el rol tenemos 2 opciones:
1-Administrador
2-Empleado

**Sentencia**
CALL sp_usuario_modificar(4,'ILLAN','Ismael','hola123',2,'muysecreto');

Id: 4

Nombre que se desea que tenga el usuario: ILLAN.

Nombre del usuario: Ismael.

Password: hola123.

Rol: 2.

**Buscar**

![Buscar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/UsBuscar.JPG?raw=true)

**Descripción**

La función de la pantalla es que busca al usuario por su Id, ya sea administrador o empleado.

**Sentencia**

CALL sp_usuario_existe(coby, hola, muy_secreto)

Nombre de usuario: coby

Contraseña: hola

Encriptación: muy secreto


**Mostrar**

![Mostrar](https://github.com/Pokies1550/Tablas/blob/master/imagenes/UsMostrar.JPG?raw=true)

**Descripción**

Esta pantalla nos muestra en un listado todos los empleados que tenemos en nuestra base de datos, empezando por su Id, número único de cada empleado, así nos se nos muestra su nombre, y el rol que es muy importante ya que nos dice si es empleado de la tienda o es administrador.

En el parámetro de la lista se puede ingresar 3 valores distintos 0, 1, 2.

0 te imprime los valores de la lista de forma ascendente según su Id.

1 te imprime los valores de la lista según su Username, su nombre de usuario de forma ascendente.

2 te imprime los valores de la lista según su Username, su nombre de usuario de forma descendente.

**Sentencia**

CALL sp_usuario_lista(1)

Parámetro 1: La lista se mostrará de forma ascendente según su Username.