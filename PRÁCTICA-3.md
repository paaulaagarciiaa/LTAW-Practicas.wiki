![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P3/wiki/fotoPrincipal.jpg)

# ÍNDICE
* [Manual de usuario](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-3#manual-de-usuario)
* [Funcionamiento](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-3#funcionamiento)
* [Mejoras](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-3#mejoras)
# MANUAL DE USUARIO
El objetivo de la práctica consiste en hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y anunciará al resto de participantes que se ha conectado alguien nuevo. Para ello hemos implementado un servidor (chat-server.js), un cliente (chat-client.js) y la página principal donde se visualiza el chat (chat.html), con su correspondiente css (chat.css).
## Back-end
### Servidor
Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io, para ello importamos las dependencias socket.io, http, express y colors y declaramos el puerto por donde el servidor escuchará, que en este caso en el puerto 9000.
Aparece en la consola del terminal cada vez que un usuario se conecta o se desconecta.
El servidor responde a los siguientes comandos, los cuales solo verá el cliente que haya enviado el comando, es importante que tiene que llevar / para que no aparezca como mensaje: 
* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha
* /hour: Nos devolverá la hora

Los mensajes sin / se envían al resto de los usuarios conectados al chat.

### Cliente
En la parte del cliente declaramos la función de audio con un tono para que cuando se envíe un mensaje suene.
También declaramos la constante username, que corresponderá al nombre de usuario y la constante msg_entry, que corresponde con los mensajes, esta sirve para cuando escribimos el mensaje en el recuadro, al pulsar enter o el botón de _Enviar_, se envía el mensaje mostrándose por pantalla y se elimina del recuadro, para que se pueda seguir escribiendo.
## Front-end
El front-end consiste en un recuadro por el cual van a aparecer los mensajes que los clientes escriban.
# FUNCIONAMIENTO
Para el funcionamiento hay que seguir una serie de pasos:
1. Instalar nodejs en el ordenador --> [INSTALAR](https://nodejs.org/en).
2. Descargar la carpeta P3 de mi repositorio --> [P3](https://github.com/paaulaagarciiaa/LTAW-Practicas/tree/main/P3).
3. Abrir un terminal en la carpeta descargada y escribir los siguientes comandos:
   * npm install
   * npm i colors
   * npm i express
   * npm i http
   * npm i socket.io
4. Escribimos en el terminal: _**chat-server.js**_
5. Cuando aparezca en la consola del terminal:
   * _Escuchando en puerto 9000_.

   Nos vamos a un navegador y escribimos _**localhost: 9000**_.
6. ¡Ahora solo queda disfrutar!

Podemos ver una animación de todo el proceso de funcionamiento:

![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P3/wiki/P3.gif)

# MEJORAS
He añadido en el chat-client.js un tono que suena cada vez que un usuario envía un mensaje y que cada usuario puede tener el nombre que quiera, además de un nuevo comando soportado en el chat-server.js, que es el /hour, que te da la hora.
# LICENCIA
![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P0/wiki/licencia.png)