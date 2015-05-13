# Instalando NOP

Para instalar NOP antes debes tener instalado
* NodeJS/ioJS

1. Crea una copia separada de la carpeta software
2. Inicia una consola de comandos (cmd en windows bash en unix) en esta carpeta
3. Ejecuta `npm install`

# Usando NOP

Asegurate de haber ejectuado todas las instrucciones de la seccion "Instalado NOP"

1. Asegurate que tu dispositivo bluetooth esta prendido, instalado y funcionando en tu pc
2. Vincula tu bluetooth con el siguiente dispositivo "NOP-Drone", la contraseña de emparejamiento es "0000"
3. Si la vinculacion tuvo exito, verifica el nombre de puerto donde esta establecida la conexion
4. ejecuta `node nop-server.js BLUETOOTH_PORT_NAME`, donde BLUETOOTH_PORT_NAME es el nombre del puerto mencionado anteriormente
5. Si ves el mensaje "Server ON in port 3000", la travesia fue exitosa y tu quadcopter esta vinculado con el servidor NOP
6. Ingresa a [http://localhost:3000/ui](http://localhost:3000/ui) y comienza a jugar con tu quadcoptero.

_NOTA:_ NOP utiliza el puerto 3000 para el webserver de la aplicacion, si utilizas este puerto o desea usar otro puerto ejecuta `node nop-server.js BLUETOOTH_PORT_NAME -p NEW_PORT` donde NEW_PORT es el puerto en que deseas iniciar el webserver. Para acceder a la webapp con el nuevo puerto ingresa "http://localhost:PUERTO/ui" donde PUERTO es el usado en NEW_PORT

Cualquier duda o error revisa la seccion "FAQ" o "Problemas frecuentes" y si no encuentras tu problema, solicita un nuevo issue con el titulo "ISSUE - Nombre de tu problema" en el cuerpo del issue detalle lo mas que puedas tu problema para poder ayudarte