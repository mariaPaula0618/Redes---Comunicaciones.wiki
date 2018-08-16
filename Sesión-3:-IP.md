# DIRECCIONES IP

**RED -->** proceso de comunicación de equipos mediante hardware y software.
la pregunta ahora es como hacemos para identificar o nombrar a cada uno de estos equipos que se comunican entre si. Todos deben conocerse para que exista dicha comunicación.

La dirección ip permite reconocer y localizar correctamente a cada equipo dentro de la red.

**Emisor** ---- Mensaje----> **Receptor**
Para que el mensaje llegue de un equipo a otro pueden existir muchos caminos o rutas, y encontrar dicho camino adecuado se denomina "proceso de enrutamiento", con la cual usamos las ip para enviar información.


### DIRECCIONAMIENTO EN INTERNET

Las dirección IP son únicas en el mundo, tal como una dirección de una casa. Sirve para identificar un único equipo.

Dirección IP = f(Red, Host)

identificar una red nos permite definir sistemas que están ubicados en un mismo segmento físico y el host identifica una estación de trabajo, servidor, enrutador.

**Nota:** Protocolo IP ---->actualmente usado en las organizaciones; formado por 32 bits.

                 **CLASES DE DIRECCIONES IP:** 

Anteriormente los las direcciones Ip se clasificaban en 5 diferentes clases y la función para encontrar los Hots tenían un tamaño fijo(**Esquema de direccionamiento Classful**), pero con el crecimiento acelerado de la Internet se debió implementar nuevos mecanismos para asignar e identificar direcciones ip (Esquema direccionamiento Classless).

**1. DIRECCIONES CLASSFUL**
En este caso la direccion ip esta dividida en dos:
   -Bits para identificar la red
   -Bits para identificar el equipo dentro de la red (Host) ----> para identificar equipos en una misma red se utiliza el metodo **"mascara de red"**, el dice que todos los bits que corresponden a una red se colocan en 1.

Las redes cuentan con diferentes tamaños, por lo cual se crearon 5 clases:
 

A) **Direcciones Clase A (Prefijo/8):** ----> Usada por redes muy grandes

 **RED**                                   **HOST**
-8 bits, primer bit  0                    -24 bits
-50% de las direcciones   
**notaciones decimal: **
-primer byte: 0-127            


B) **Direcciones Clase B (Prefijo/16):** ----> Usada por redes grandes

**RED**                                   **HOST**
-16 bits, dos primeros bits 1 0          -16 bits
-25% de las direcciones
**notaciones decimal: **
-primer byte: 128-191

C) **Direcciones Clase C (Prefijo/24):** ----> Usada por Redes Pequeñas

**RED**                                   **HOST**
-24 bits, dos tres bits 1 1 0           - 8 bits
-12.5% de las direcciones
**notaciones decimal: **
-primer byte: 192-223

**----> Ambas usadas en situaciones especiales**

D) Direcciones Clase D:
--> implementar comunicaciones multicast. Enviar mensajes desde un hosts hacia un grupo de hosts.
**RED**                                   
-primeros 4 bits 1 1 1 0           

E) Dirección Clase E:
--> Fines experimentales, no se permite el uso general
**RED**                                   
-primeros 4 bits 1 1 1 1           


                 **LIMITACIONES DE DIRECCIONAMIENTO**

Anteriormente el espacio para direcciones era limitado lo que llevo tomar medidas para eliminar el problema de escasez de dirección las cuales son 👍 

* Crear un sub-espacio (subnetting)
* Classles Interdomain Routing (CIDR)
* Direccionamiento privado y Traductor de direcciones de Red (NAT)

          **DIRECCIONES CLASSLESS**
Direcciones sin clases----> se habla solo sobre un prefijo de red y camppo host.

DIRECCIONES DE LOOPBACK