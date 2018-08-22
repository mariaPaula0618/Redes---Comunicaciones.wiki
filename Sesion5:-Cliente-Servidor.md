# Arquitectura Cliente/Servidor

Cliente--> pc con interfaz grafica

Servidor --> Bases de datos y/o aplicaciones

Cliente y Servidor --> conexion a traves de red --> Canal de comunicación.

![](https://programacion7ulatsaavas.files.wordpress.com/2016/05/dollarphotoclub_52415968-mobile.jpg?w=453)

### Proceso cliente:
* Cliente: Equipos livianos. --> Realiza solicitudes (Solicita servicios).
Este proceso es activo ya que de aquí parte toda la interacción. (inicia ejecución) actuando como front-end

###  Proceso Servidor:
* Servidor (Nodo): Es visto como la maquina poderosa con mayores recursos de hardware. --> Responde solicitudes (Provee servicios).

Este proceso es pasivo ya que solo se encarga de responder a la solicitud hecha por el cliente ademas se ejecuta en background (sin establecer interfaz). Actuando como back-end.


**--> (Front-end y Back-end son términos utilizados para indicar cual es el usuario inicial de las interfaces)**

### Algunos sistemas Cliente/Servidor:
* Servidores de impresion (impresoras)
* Servidores de archivos (discos duros)
* Servidores de bases de datos (bases de datos)
* Servidores groupware (trabajo en grupo simultaneo)


## TIPOS ARQUITECTURA CLIENTE/SERVIDOR

### Dos niveles

Comunicaciones directa entre cliente y servidor --> consta de dos computadores.
Usada en ambientes pequeños sin proyección a crecer.

### Tres niveles

Existe un agente entre cliente y servidor el cual esta dividido en 3 capas

![](http://www.geocities.ws/cei_world/images/3tier.gif)

El agente actua como un Monitor de transacciones y se encarga de no permitir la saturación del servidor ademas de proveer respuesta a la solicitudes. Tiene como ventajas en no afectar al cliente con cambios como el idioma del servidor o con el Back-end pero se debe tener en constante 



