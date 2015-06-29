Respuesta: El proveedor 'Microsoft.Jet.OLEDB.4.0' no está registrado en el equipo loc
He encontrado la solución por otro lado.
Para solucionar el problema cuando se publica una web con IIS7 hay que hacer lo siguiente:

El problema es que OLEDB es una plataforma de 32 bits y el IIS de la maquina en que estoy tratando de levantar la pagina es de 64 bits entonces es por eso que daba dicho problema.

La solución es entrar a el Administrador de IIS y en los grupos de aplicaciones hay que buscar el grupo donde tenemos nuestra pagina, en las configuraciones avanzadas tenemos que buscar en el grupo general el apartado "Habilitar aplicaciones de 32 bits" y pasarlo de False a True

Por fin funciona