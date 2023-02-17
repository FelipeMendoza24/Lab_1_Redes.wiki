#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describirá y explicará la creación de una red creada en Packet Tracer para que Carlos Ronaldo y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares.

## Construcción de la red
Para crear la red se utilizó Packet Tracer, el programa de Cisco para la simulación de redes. En un documento en blanco se añadieron varios dispositivos, primero los que utilizaría Carlos Ronaldo y su familia, como una PC, dos computadores portátiles y tres celulares inteligentes, para luego añadir los dispositivos que permitieran la conexión a internet, como el Modem, el Router inalámbrico (WRT300N)[6], la nube(PT-Cloud) y el servidor. El PC se conectó desde su puerto de FastEthernet a través de un cable de cobre de conexión directa al puerto Ethernet1 del router, a diferencia de  los computadores portátiles y los celulares que se conectaron al router de forma inalámbrica, con de Wifi. El router utilizó su puerto internet para conectase al puerto 1 del modem con otro cable de cobre de conexión directa, mientras que la conexión del modem a través del puerto 1 fue con un cable coaxial hasta el puerto Ethernet de la nube. Finalmente, en el puerto Ethernet 6 de la nube se conectó un cable de cobre de conexión directa para la conexión del puerto FastEthernet del servidor. 
####
Después de realizar las conexiones de los dispositivos, se continuo con la configuración de estos, empezando por el router inalámbrico. Para realizar esta configuración fue necesario entrar a la pestaña “GUI” y luego “Wireless” para cambiar el nombre de la red, la cual se renombro como HogarCarlos, para efectos realistas. En la pestaña Setup, se habilito el DHCP Server [7], dejando los datos puestos por default, pero agregando una nueva Static DNS, poniendo un DNS aleatoria (205.55.221.201) [8]. Luego se configuró los computadores portátiles, y se tuvo que cambiar el módulo de Ethernet a uno inalámbrico, WPC300N. En la pestaña de Desktop de estos se selecciona la opción de Wireless PC/Connect y se selecciona la red antes creada (HogarCarlos) y se guarda para finalizar la conexión de los portátiles. Pasando ahora a la configuración del PC, en la pestaña desktop de esta, se seleccionó la opción de IP Configuration y se habilita DHCP, para que este adquiera una IP. Para la conexión de los smartphones, en la pestaña de cada uno de config, en Wireless0, se cambia el “default” de SSID a HogarCarlos y ahí se crea su conexión inalámbrica con el router. 
####
Ahora para configurar la nube de internet, se tuvo que instalar dos módulos: el módulo PT-CLOUD-NM-1CX, y el módulo PT-CLOUD-NM-1CFE. El primer módulo es para el servicio del cable modem, y el segundo para la conexión de cable Ethernet. Después de instalar los módulos, se debe configurar el tipo de proveedor (utilizando la interfaz de Ethernet y el tipo de proveedor es cable), y así escoger el puerto de origen (Coaxial) y el puerto de destino (Ethernet). Después de esto se configuro el servidor. Para esto se enciende el servidor DHCP, y se le asigna la puerta de enlace predeterminada y el servidor DNS que se definio en el router (205.55.221.201), también se determinó la IP, la máscara subred y el número máximo de usuarios. Ahora, para el servidor DNS, se nombró como servidor Cisco.com, con dirección  205.55.221.201, con un tipo de registro A. Adicionalmente, en la interfaz FastEthernet se configuró la IP y la máscara subred en el servidor Cisco.com.
####
Por último, se debe verificar la conectividad a la PC, entrando a su navegador web y buscando la página anteriormente creada. Este paso se realiza con los computadores portátiles y los smartphones. Y para finalizar, se utiliza el comando “ping cisco.com” para verificar la conectividad con el servidor, completando el reto del laboratorio.
####
Adicionalmente es importante mencionar que se realizo una parte fisica, que en terminos de funcionalidad no afecta significativamente pero se realizo para una mejor aproximación de lo que sería un caso de la vida real. Donde se creo la ciudad de San Francisco con sus oficinas para ubicar los servidores donde se alojo la pagina de cisco.com y la ciudad de Bogotá donde estaría ubicado Carlos y su familia. 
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
Al completar el laboratorio para que la red proporcionara la navegación hasta la pagina cisco.com, el unico servicio con el que cuenta la red, es la navegación.
### Modelos: 
En Packet Tracer, muestra el modelo utilizado de cada envio de datos, aqui se puede ver que utiliza el modelo OSI para esto.
### Protocolos: 
IP, DHCP, STP, DTP. Estos fueron los protocolos mostrados por Packet tracer, y al revisar su significados concuerdan con lo que se realizó.

## Conclusiones:

En conclusión, al utilizar internet de una forma tan cotidiana como se hace hoy en día, se tiene la creencia que este movimiento de datos es fácil y rápido de hacer, pero al hacer el ejercicio de crear una red domestica para navegar por una página, fue posible evidenciar la complejidad de estas acciones, pues se requieren de varios dispositivos y la configuración de todos estos. Adicionalmente, en este ejercicio se reforzaron los temas vistos en clase y se pusieron en práctica, de manera simulada, pero en una utilización más cotidiana, facilitando su comprensión. Finalmente, la realización de esta wiki, fortaleció aún más lo realizado en el laboratorio, pues se tuvo que profundizar más en cada paso hecho y en qué características de la red estaban presentes.

## Desafíos encontrados:

El primer desafío que se encontró fue la creación del DNS, pues no se tenia claro si este número podía o no ser aleatorio. El segundo desafío encontrado, fue la definición de servicios de nuestra red, pues no se tiene la experiencia en las redes para poder definir si esta presta un buen servicio de confiabilidad, disponibilidad, escalabilidad, etc. Finalmente, el ultimo desafío encontrado fue crear la Wiki de forma estética y práctica, ya que no se contaba con experiencia previa.

## Referencias:

[1] S. Culoccioni. "Diseño y simulación de redes con Cisco Packet Tracer". Solvetic. [https://www.solvetic.com/tutoriales/article/1677-diseño-y-simulación-de-redes-con-cisco-packet-tracer/](https://www.solvetic.com/tutoriales/article/1677-dise%C3%B1o-y-simulaci%C3%B3n-de-redes-con-cisco-packet-tracer/) (accedido el 17 de febrero de 2023).

[2] Techquickie. Routers vs. Switches vs. Access Points - And More. (27 de enero de 2017). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=Vc16CCAAz7Q

[3] PowerCert Animated Videos. Hub, Switch, & Router Explained - What's the difference? (24 de marzo de 2017). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=1z0ULvg_pW8

[4] PowerCert Animated Videos. Modem vs Router - What's the difference? (6 de marzo de 2018). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=Mad4kQ5835Y

[5] Yuria WorkShops. Packet Tracer Configuración de una Red Sencilla. (25 de noviembre de 2016). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=5jVN4sHllq0

[6] CARLOS ALEJANDRO FLORES HILAZACA. 1125 - CREAR UNA RED SIMPLE CON PACKET TRACER. (19 de abril de 2020). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=FA0D6bQjPg4

[7] Microsoft. "Protocolo de configuración dinámica de host (DHCP)". Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top (accedido el 17 de febrero de 2023).

[8] J. Bogna. "What Is DNS? Everything You Need to Know About the Web's Phone Book". PCMAG. https://www.pcmag.com/how-to/what-is-dns-how-it-works-domain-name-system (accedido el 17 de febrero de 2023).

[9] Eye on Tech. What is TCP/IP and How Does It Work? (14 de noviembre de 2019). Accedido el 17 de febrero de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=614QGgw_FA4