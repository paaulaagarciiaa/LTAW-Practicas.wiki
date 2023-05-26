![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P1/wiki/AA20F883-5E8F-4DE0-91B6-82A7BEF87B80.jpg)

# ÍNDICE
* [Manual de usuario](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-1#manual-de-usuario)
* [Funcionamiento](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-1#funcionamiento)
* [Mejoras](https://github.com/paaulaagarciiaa/LTAW-Practicas/wiki/PRÁCTICA-1#mejoras)
# MANUAL DE USUARIO
El objetivo de la práctica consiste en hacer una aplicación web de una tienda básica, en mi caso de una tienda de juguetes. Esta aplicación web consta tanto un servidor web (back-end) como de la presentación al usuario (front-end).
## Servidor web 
El servidor web se ha implementado utilizando node.js, este se encuentra en el script tienda.js, que lleva acabo la siguiente estructura:
* Implementación de los módulos: url, http y fs.
* Puerto 9000 donde escucha el servidor.
* Página html de error por si se solicita un recurso no disponible (error.html).
* Activamos el servidor con .listen(puerto).
## Front-end
El front-end consiste en una tienda de juguetes, con 4 tipos de productos, que estos son _Monopoly_, _Nenuco_, _Lego_ y _Playmobil_, si pinchamos en alguno de esos 4 productos, nos aparecerá otra página con 4 productos distintos correspondientes al tema al cual hemos pinchado, si volvemos a pinchar, nos aparecerá información de ese producto y su precio correspondiente. Cada página consta de un html y un css para definir el estilo, siendo el de la página principal tienda.html y tienda.css. En la página principal también podemos encontrar alguna información de la tienda como su página de instragram, de Facebook o la localización de las distintas tiendas. En cada página podemos volver a la página anterior o a la página de inicio presionando el botón situado en la esquina superior izquierda.
# FUNCIONAMIENTO
Para el funcionamiento hay que seguir una serie de pasos:
1. Instalar nodejs en el ordenador --> [INSTALAR](https://nodejs.org/en).
2. Descargar la carpeta P1 de mi repositorio --> [P1](https://github.com/paaulaagarciiaa/LTAW-Practicas/tree/main/P1).
3. Abrir un terminal en la carpeta descargada y escribir: _node tienda.js_
4. Cuando aparezca en la consola del terminal:
   * _Escuchando en puerto 9000_

   * _localhost: 9000_

   Nos vamos a un navegador y escribimos _**localhost: 9000**_.
5. ¡Ahora solo queda disfrutar!

Podemos ver una animación de todo el proceso de funcionamiento:

![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P1/wiki/P1.gif)

# MEJORAS
He añadido mejoras en el front-end como poner un css distinto en cada html y poder retroceder a la página anterior sin necesidad de ir a la página principal.
# LICENCIA
![](https://github.com/paaulaagarciiaa/LTAW-Practicas/blob/main/P0/wiki/licencia.png)