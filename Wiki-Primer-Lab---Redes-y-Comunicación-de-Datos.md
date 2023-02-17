#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describirá y explicará la creación de una red creada en Packet Tracer para que Carlos Ronaldo y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares.

## Construcción de la red
Para crear la red se utilizó Packet Tracer, el programa de Cisco para la simulación de redes. En un documento en blanco se añadieron varios dispositivos, primero los que utilizaría Carlos Ronaldo y su familia, como una PC, dos computadores portátiles y tres celulares inteligentes, para luego añadir los dispositivos que permitieran la conexión a internet, como el Modem, el Router inalámbrico (WRT300N), la nube(PT-Cloud) y el servidor. El PC se conectó desde su puerto de FastEthernet a través de un cable de cobre de conexión directa al puerto Ethernet1 del router, a diferencia de  los computadores portátiles y los celulares que se conectaron al router de forma inalámbrica, con de Wifi. El router utilizó su puerto internet para conectase al puerto 1 del modem con otro cable de cobre de conexión directa, mientras que la conexión del modem a través del puerto 1 fue con un cable coaxial hasta el puerto Ethernet de la nube. Finalmente, en el puerto Ethernet 6 de la nube se conectó un cable de cobre de conexión directa para la conexión del puerto FastEthernet del servidor. 
####
Después de realizar las conexiones de los dispositivos, se continuo con la configuración de estos, empezando por el router inalámbrico. Para realizar esta configuración fue necesario entrar a la pestaña “GUI” y luego “Wireless” para cambiar el nombre de la red, la cual se renombro como CasaCarlos, para efectos realistas. En la pestaña Setup, se habilito el DHCP Server, dejando los datos puestos por default, pero agregando una nueva Static DNS, poniendo una IP aleatoria (205.55.221.201). Luego se configuró los computadores portátiles, y se tuvo que cambiar el módulo de Ethernet a uno inalámbrico, WPC300N. En la pestaña de Desktop de estos se selecciona la opción de Wireless PC/Connect y se selecciona la red antes creada (CasaCarlos) y se guarda para finalizar la conexión de los portátiles. Pasando ahora a la configuración del PC, en la pestaña desktop de esta, se seleccionó la opción de IP Configuration y se habilita DHCP, para que este adquiera una IP. Para la conexión de los smartphones, en la pestaña de cada uno de config, en Wireless0, se cambia el “default” de SSID a CasaCarlos y ahí se crea su conexión inalámbrica con el router. 
####
Ahora para configurar la nube de internet, se tuvo que instalar dos módulos: el módulo PT-CLOUD-NM-1CX, y el módulo PT-CLOUD-NM-1CFE. El primer módulo es para el servicio del cable modem, y el segundo para la conexión de cable Ethernet. Después de instalar los módulos, se debe configurar el tipo de proveedor (utilizando la interfaz de Ethernet y el tipo de proveedor es cable), y así escoger el puerto de origen (Coaxial) y el puerto de destino (Ethernet). Después de esto se configuro el servidor. Para esto se enciende el servidor DHCP, y se le asigna la puerta de enlace predeterminada y el servidor DNS que se definio en el router (205.55.221.201), también se determinó la IP, la máscara subred y el número máximo de usuarios. Ahora, para el servidor DNS, se nombró como servidor Cisco.com, con dirección  205.55.221.201, con un tipo de registro A. Adicionalmente, en la interfaz FastEthernet se configuró la IP y la máscara subred en el servidor Cisco.com.
####
Por último, se debe verificar la conectividad a la PC, entrando a su navegador web y buscando la página anteriormente creada. Este paso se realiza con los computadores portátiles y los smartphones. Y para finalizar, se utiliza el comando “ping cisco.com” para verificar la conectividad con el servidor, completando el reto del laboratorio.

## Caracteristicas de la red creada

### Elementos de red:
* Host: PC, laptops, celulares.
* Sistema intermediario: Modem, router inalámbrico. 
* Enlaces: cable de cobre de conexión directa y cable coaxial. 
### Tipos de redes:
En este caso contamos con una red de área local (LAN), el cual trabaja con un medio guiado el cual enlaza los dispositivos mediante un sistema físico de cables: en este caso un cable coaxial, y cables de conexión directa de Ethernet.
### Topología de red: 
La topología empleada fue la red en estrella, ya que los dispositivos están conectados a un sistema intermediario, o un switch, central.
### Arquitectura: 
Client-Server
### Servicios: 
Escalabilidad, entre otros
### Modelos: 
Modelo TCP/IP
### Protocolos: 
IP, Wifi, DHCP, DNS

## Conclusiones:

En conclusión, al utilizar internet de una forma tan cotidiana como se hace hoy en día, se tiene la creencia que este movimiento de datos es fácil y rápido de hacer, pero al hacer el ejercicio de crear una red domestica para navegar por una página, fue posible evidenciar la complejidad de estas acciones, pues se requieren de varios dispositivos y la configuración de todos estos. Adicionalmente, en este ejercicio se reforzaron los temas vistos en clase y se pusieron en práctica, de manera simulada, pero en una utilización más cotidiana, facilitando su comprensión. Finalmente, la realización de esta wiki, fortaleció aún más lo realizado en el laboratorio, pues se tuvo que profundizar más en cada paso hecho y en qué características de la red estaban presentes.

## Desafíos encontrados:

El primer desafío que se encontró fue la creación del DNS, pues no se tenia claro si este número podía o no ser aleatorio. El segundo desafío encontrado, fue la definición de servicios de nuestra red, pues no se tiene la experiencia en las redes para poder definir si esta presta un buen servicio de confiabilidad, disponibilidad, escalabilidad, etc. Finalmente, el ultimo desafío encontrado fue crear la Wiki de forma estética y práctica, ya que no se contaba con experiencia previa.