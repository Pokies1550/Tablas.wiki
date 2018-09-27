//Se ingresa el id del usuario que deseas eliminar

CALL sp_usuario_eliminar(2);


CALL sp_usuario_existe(coby, hola, muy_secreto);

//Si se ingresa el el parámetro "0" se imprime los datos según su id

//Si se ingresa el el parámetro "1" se imprime los datos según su nombre de forma ascendente

//Si se ingresa el el parámetro "2" se imprime los datos según su nombre descendente

Call sp_usuario_lista(1);

//Se ingresa en el primer parámetro el id que deseas modificar

//Se ingresa en el segundo parámetro el nombre de usuario que deseas modificar

//Se ingresa en el tercero parámetro el nombre que deseas modificar

//Se ingresa en el cuarto parámetro la contraseña que deseas modificar

//Se ingresa en el quinto parámetro el rol que deseas modificar

//Se ingresa en el sexto parámetro al crepitación que deseas modificar

CALL sp_usuario_modificar(4,'ILLAN', 'Ismael', 'hola123', 2 , 'muysecreto');

//Se ingresa en el primer parámetro el nombre de usuario que deseas que tenga el usuario

//Se ingresa en el segundo parámetro el nombre que deseas tenga el usuario

//Se ingresa en el tercero parámetro la contraseña que tenga el usuario

//Se ingresa en el cuarto parámetro el rol que deseas que tenga el usuario

//Se ingresa en el quinto parámetro al crepitación que tengac el usuario

CALL sp_usuario_nuevo('ILLAN', 'Ismael', 'hola123', 2 , 'muysecreto');