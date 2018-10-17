CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_usuarios_nuevo`(pusername varchar(40),
                                                 pnombe varchar(50),
                                                 ppassword varchar(40),
                                                 prol int,
                                                 pclave text)
BEGIN
INSERT INTO `usuarios`
(
`nombre`,
`username`,
`password`,
`rol`)
VALUES
(pnombre,pusername,
aes_encrypt(ppassword,pclave),
prol);
END