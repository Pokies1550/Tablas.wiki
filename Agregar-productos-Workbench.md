CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_productos_nuevo`(pcodigo_barra varchar(40),
                                                 pprecio int,
                                                 pultima_entrada varchar(40),
                                                 pstock int,
                                                 pcategoria varchar(40))
BEGIN
INSERT INTO `productos`
(
`codigo_barra`,
`precio`,
`ultima_entrada`,
`stock`,
`categoria`)
VALUES
(pcodigo_barra,pprecio,
pultima_entrada,pstock,
pcategoria);
END