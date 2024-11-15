# **Laboratorio de Redes IPv6 en Coexistencia con Redes IPv4**

## **Resumen**

Este laboratorio se centra en la implementación de una red empresarial que soporta la coexistencia de IPv4 e IPv6, aprovechando tecnologías de LAN y WAN para brindar conectividad en una red corporativa. La topología se simuló en Cisco Packet Tracer, empleando un esquema de direccionamiento dual-stack (IPv4/IPv6) y configurando servicios esenciales de red como DHCP, DNS, HTTP, SNMP para facilitar la administración de dispositivos y la comunicación en la red.

En este proyecto, se implementaron métodos de migración como Tunneling para garantizar la interoperabilidad entre IPv4 e IPv6, asegurando la conectividad entre dispositivos que utilizan diferentes versiones del protocolo IP. Además, se configuró una VPN basada en IPsec para habilitar una conexión segura entre las distintas intranets, protegiendo el tráfico de datos en la red.

Para el monitoreo de activos de TI en tiempo real, se desarrolló una solución llamada Tracker, que emplea sockets para la comunicación entre aplicaciones ubicadas en distintas partes de la red. Esta solución permite a los administradores monitorear variables críticas de los dispositivos, como la temperatura y la velocidad del procesador, y recibir alertas en caso de valores fuera del rango esperado.

El laboratorio también incluyó configuraciones avanzadas de seguridad mediante el uso de Access Control Lists (ACLs) para restringir el acceso a servicios en función de los perfiles de usuario. Estas listas de control de acceso fueron configuradas en los routers de las intranets para asegurar que los dispositivos en segmentos específicos solo accedan a los servicios permitidos.

Este proyecto no solo proporciona una red robusta y segura, sino que también demuestra la importancia de la coexistencia de IPv4 e IPv6 en entornos empresariales modernos. La infraestructura implementada permite una transición gradual a IPv6 mientras se mantiene la compatibilidad con sistemas y servicios basados en IPv4, lo cual es esencial en la era actual de redes heterogéneas.

## 1. Introducción 

La evolución de las redes de comunicación y la expansión del Internet han impulsado la necesidad de migrar de IPv4 a IPv6, principalmente debido a la limitación en el número de direcciones IP disponibles en IPv4. Sin embargo, la migración completa hacia IPv6 representa un desafío, ya que muchas redes empresariales todavía dependen de infraestructuras basadas en IPv4. En este contexto, la coexistencia de ambas versiones del protocolo es esencial para asegurar una transición sin interrupciones, garantizando al mismo tiempo la conectividad y seguridad de los servicios críticos de red [5].

Este laboratorio explora la configuración y coexistencia de redes IPv4 e IPv6 en una topología de red empresarial simulada en Cisco Packet Tracer. El objetivo principal es implementar una red dual-stack, en la cual tanto IPv4 como IPv6 están configurados simultáneamente en los dispositivos de red. La topología incluye múltiples VLANs, configuraciones de enrutamiento entre segmentos de red internos y externos, y servicios de red básicos como DHCP, DNS y HTTP [1].

Además de la configuración de dual-stack, se han implementado métodos de migración como Tunneling, que permite encapsular tráfico IPv6 dentro de paquetes IPv4 para asegurar la comunicación entre dispositivos que operan en redes IPv4. También se configuró una VPN basada en IPsec para proteger las comunicaciones entre las intranets, garantizando la confidencialidad y autenticidad de los datos transmitidos a través de Internet [2].

Una característica innovadora de este laboratorio es la implementación de la solución Tracker, una aplicación de monitoreo en tiempo real que permite seguir el estado de los activos informáticos en la red. Esta solución se basa en la comunicación a través de sockets y permite monitorear variables críticas como la temperatura y la velocidad del procesador, generando alertas cuando los valores superan los umbrales establecidos [3].

Este proyecto demuestra la importancia de diseñar una infraestructura de red capaz de soportar tanto IPv4 como IPv6, lo cual es crucial para asegurar la conectividad y escalabilidad en entornos empresariales modernos [6].

## 2. Objetivos

Este laboratorio tiene como objetivo principal la implementación de una red empresarial en la que coexisten los protocolos IPv4 e IPv6, utilizando un enfoque dual-stack y tecnologías de seguridad avanzadas. A continuación, se presentan los objetivos específicos:

**1. Desarrollar un esquema de direccionamiento IPv4 e IPv6**

Crear un esquema de direccionamiento eficiente que permita la coexistencia de ambas versiones del protocolo en la red. Este esquema debe asegurar la conectividad y escalabilidad necesarias para soportar servicios y dispositivos en distintos segmentos de la red.

**2. Configurar una topología de red dual-stack en Cisco Packet Tracer**

Implementar una topología de red en Cisco Packet Tracer que soporte tanto IPv4 como IPv6, utilizando VLANs para segmentar la red y facilitar la administración de dispositivos. La topología debe incluir routers, switches y dispositivos terminales configurados para operar en un entorno de coexistencia de protocolos.

**3. Implementar servicios esenciales de red (DHCP, DNS, HTTP)**

Configurar servicios de red básicos para optimizar la administración de direcciones IP y la resolución de nombres de dominio, asegurando que todos los dispositivos en la red puedan comunicarse de manera eficiente y acceder a servicios críticos.

**4. Implementar métodos de migración de IPv4 a IPv6**

Aplicar tecnologías de migración como Dual Stack y Tunneling para permitir la interoperabilidad entre dispositivos en redes IPv4 e IPv6. Estos métodos garantizarán que la red pueda adaptarse a la transición hacia IPv6 sin afectar la conectividad de los dispositivos que aún dependen de IPv4 [5].

**5. Configurar una VPN basada en IPsec para la seguridad de la red**

Establecer una conexión segura entre las distintas intranets mediante una VPN con IPsec, protegiendo los datos sensibles que se transmiten a través de la red y garantizando la confidencialidad y autenticidad de las comunicaciones [2].

**6. Desarrollar la solución Tracker para el monitoreo de activos**

Implementar una aplicación de monitoreo en tiempo real que permita seguir el estado de activos críticos en la red, como la temperatura y la velocidad del procesador de los dispositivos. La aplicación debe generar alertas cuando se superen los valores definidos, utilizando sockets para la comunicación entre aplicaciones [3].

**7. Evaluar y verificar la configuración mediante pruebas de conectividad y seguridad**

Realizar pruebas exhaustivas de conectividad entre dispositivos y segmentos de la red, verificando el funcionamiento de las VLANs, el enrutamiento inter-VLAN y los métodos de migración. También se evaluará la efectividad de las configuraciones de seguridad y de la aplicación de monitoreo.

## 3. Metodología

Para lograr los objetivos planteados en este laboratorio, se siguió una metodología estructurada en varias etapas, abarcando desde el diseño de la topología hasta la configuración de servicios y la implementación de mecanismos de seguridad. A continuación, se describen los pasos principales de la metodología.

### 3.1 Diseño de la Topología de Red

![Imagen de topología](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/topolog%C3%ADa.png)

La primera fase consistió en el diseño de una topología de red que soporta la coexistencia de IPv4 e IPv6. Utilizando Cisco Packet Tracer, se implementó una red empresarial segmentada en varias VLANs, que representan diferentes departamentos y roles dentro de la organización. La topología se dividió en las siguientes secciones:

* **DMZ (Zona Desmilitarizada)**: Contiene servidores críticos como el servidor web, el servidor DNS y el Tracker Server para monitoreo de activos.
* **Intranet Bogotá (BOG)**: Incluye estaciones de trabajo y dispositivos de impresión en VLANs separadas.
* **Intranet Madrid (MAD)**: Contiene estaciones de trabajo adicionales y un dashboard para la visualización del monitoreo de activos.
* **Internet (WAN)**: Red intermedia que conecta las intranets y la DMZ, utilizando IPv4 para la comunicación externa.

### 3.2 Esquema de Direccionamiento IPv4 e IPv6



Se desarrolló un esquema de direccionamiento detallado para ambas versiones de IP, basado en las necesidades de cada segmento de la red. Para IPv4, se utilizaron subredes específicas para cada VLAN, mientras que para IPv6 se asignaron prefijos únicos a cada sección de la red. Este esquema fue diseñado para garantizar una asignación eficiente de direcciones y asegurar la conectividad entre los dispositivos, cumpliendo con los estándares de diseño estructurado de redes [7].

**Intranet BOG**
El espacio de direccionamiento original asignado es 2001:1200:A16::/48, que se ha dividido en cuatro subredes IPv6 con prefijo /64 para soportar la autoconfiguración de direcciones (SLAAC). Esta configuración permite que los dispositivos generen sus direcciones automáticamente, aprovechando el amplio rango de direcciones que proporciona IPv6. Cada VLAN tiene una función específica dentro de la red, lo que facilita el control y la administración del tráfico.
Asignación de VLANs y Propósito
1.	VLAN Guest (2001:1200:A16:AA::/64): Asignada para dispositivos de invitados, proporcionando un segmento de red aislado para mejorar la seguridad.
2.	VLAN Internal (2001:1200:A16:BB::/64): Usada para los dispositivos internos de la organización, donde se requiere acceso regular y seguro a los recursos de la red.
3.	VLAN Servers and Printers (2001:1200:A16:CC::/64): Dedicada a servidores e impresoras, lo cual permite aplicar políticas de seguridad específicas y segmentar los recursos críticos.
4.	VLAN Nativa (2001:1200:A16:EE::/64): Reservada para la administración y conexiones predeterminadas de la red, ofreciendo un espacio flexible para la gestión.

**Asignación de VLANs y Propósito**
| Subnet Description        | Network Address/CIDR     | First Usable Host Address  |
|---------------------------|--------------------------|----------------------------|
| VLAN Guest                | `2001:1200:A16:AA::/64` | `2001:1200:A16:AA::1`      |
| VLAN Internal             | `2001:1200:A16:BB::/64` | `2001:1200:A16:BB::1`      |
| VLAN Servers and Printers | `2001:1200:A16:CC::/64` | `2001:1200:A16:CC::1`      |
| VLAN Nativa               | `2001:1200:A16:EE::/64` | `2001:1200:A16:EE::1`      |

**Intranet MAD**

El espacio de direccionamiento IPv6 original para la Intranet Madrid es 2001:1200:B26::/48, el cual se subdividió en cuatro subredes con prefijo /64. Este tamaño de subred permite la autoconfiguración de direcciones (SLAAC), optimizando la administración de dispositivos dentro de cada VLAN.

* VLAN Guest (2001:1200:B26:50::/64): Red destinada a los dispositivos de invitados, garantizando un entorno aislado y seguro.

* VLAN Internal (2001:1200:B26:60::/64): Subred principal para los dispositivos internos, proporcionando un acceso confiable y controlado a los recursos internos de la red.

* VLAN Servers and Printers (2001:1200:B26:70::/64): Segmento específico para servidores e impresoras, permitiendo una administración más segura y dedicada para estos recursos.

* VLAN Nativa (2001:1200:B26:70::/64): Similar a la configuración en otras áreas de la red, esta subred se reserva para la comunicación nativa y puede incluir dispositivos de administración o conexiones sin restricciones específicas.


| Subnet Description         | Network Address/CIDR        | First Usable Host Address     |
|----------------------------|-----------------------------|-------------------------------|
| VLAN Guest                 | `2001:1200:B26:50::/64`    | `2001:1200:B26:50::1`         |
| VLAN Internal              | `2001:1200:B26:60::/64`    | `2001:1200:B26:60::1`         |
| VLAN Servers and Printers  | `2001:1200:B26:70::/64`    | `2001:1200:B26:70::1`         |
| VLAN Nativa                | `2001:1200:B26:70::/64`    | `2001:1200:B26:70::1`         |

**Internet**

Para asignar direcciones IP a 10 interfaces en la zona de routers, se partió de un espacio de direccionamiento original de 192.0.6.0/24. Un prefijo /24 permite hasta 256 direcciones IP, pero como se necesitaban subredes más pequeñas y específicas para conexiones punto a punto entre interfaces, se optó por dividir el espacio en subredes de prefijo /30.

Cada subred /30 proporciona 4 direcciones (2 de ellas asignables a dispositivos y 2 reservadas: una para la red y otra para el broadcast). Esto es ideal para enlaces punto a punto, ya que solo se requieren dos direcciones utilizables por subred. Para cubrir 10 interfaces, se crearon 5 subredes /30, cubriendo así todas las interfaces necesarias.

Cálculo de las Subredes
A partir del prefijo /24, dividir en subredes /30 implica ir incrementando en bloques de 4 direcciones en el cuarto octeto. Esto genera las siguientes subredes:

Network Address: 192.0.6.0
First Usable Host: 192.0.6.1
Second Usable Host: 192.0.6.2
Broadcast: 192.0.6.3
192.0.6.4/30

Network Address: 192.0.6.4
First Usable Host: 192.0.6.5
Second Usable Host: 192.0.6.6
Broadcast: 192.0.6.7
192.0.6.8/30

Network Address: 192.0.6.8
First Usable Host: 192.0.6.9
Second Usable Host: 192.0.6.10
Broadcast: 192.0.6.11
192.0.6.12/30

Network Address: 192.0.6.12
First Usable Host: 192.0.6.13
Second Usable Host: 192.0.6.14
Broadcast: 192.0.6.15
192.0.6.16/30

Network Address: 192.0.6.16
First Usable Host: 192.0.6.17
Second Usable Host: 192.0.6.18
Broadcast: 192.0.6.19

| Subnet Description | Network Address/CIDR | First Usable Host Address | Second Usable Host Address | Broadcast Address |
|--------------------|----------------------|---------------------------|----------------------------|-------------------|
| Subnet 1          | 192.0.6.0/30         | 192.0.6.1                 | 192.0.6.2                  | 192.0.6.3        |
| Subnet 2          | 192.0.6.4/30         | 192.0.6.5                 | 192.0.6.6                  | 192.0.6.7        |
| Subnet 3          | 192.0.6.8/30         | 192.0.6.9                 | 192.0.6.10                 | 192.0.6.11       |
| Subnet 4          | 192.0.6.12/30        | 192.0.6.13                | 192.0.6.14                 | 192.0.6.15       |
| Subnet 5          | 192.0.6.16/30        | 192.0.6.17                | 192.0.6.18                 | 192.0.6.19       |


### 3.3 Configuración de VLANs y Trunks

![show vlan brief SW1_Intranet](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/show_vlan_brief_SW_BOG.png)

![Show vlan brief MLS_Intranet Madrir](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/show_vlan_brief_ML_MADRID.png)

Para segmentar la red, se configuraron varias VLANs en los switches de cada intranet. Las VLANs separan los diferentes tipos de dispositivos y usuarios, mejorando la seguridad y organización de la red. Además, se configuraron enlaces trunk en los switches y en el router principal para permitir el tráfico inter-VLAN a través de las interfaces de router [6].

1. **VLAN de Invitados**: Para dispositivos con acceso limitado.
2. **VLAN de Internos**: Para dispositivos internos de empleados.
3. **VLAN de Servidores**: Para los servidores críticos.
4. **VLAN Nativa**: Para administración y tráfico de gestión.

### 3.4 Enrutamiento y comunicación Inter e Intra VLANs

**Intranet BOG**
- Las Intranet BOG cuenta con cuatro VLANs (Guest, Internal, Server/Printer, Native). Para gestionar el tráfico entre VLANs y permitir la comunicación inter VLAN, se configuraron enlaces troncales en las interfaces que interconectan los switches y el router R1_BOG.
- El protocolo IEEE 802.1q se emplea para el etiquetado de VLANs en los enlaces troncales. En el router R1_BOG, se configuraron subinterfaces para cada VLAN, asignando una subinterfaz para cada ID de VLAN, permitiendo así el enrutamiento entre VLANs mediante Inter-VLAN Routing.

**Intranet MAD**
- En la Intranet MAD, también se implementaron cuatro VLANs y se cuenta con un switch de capa 3 (Multilayer Switch 3560-24PS) .
- A pesar de la presencia de un switch de capa 3, el enrutamiento entre VLANs en esta intranet es gestionado por el router R2_ESP. Al igual que en la Intranet BOG, se utilizaron enlaces troncales en las interfaces que conectan los switches, y el protocolo IEEE 802.1q se configuró en las interfaces de enlace troncal para el etiquetado de VLANs.

**Configuración de Protocolos de Enrutamiento en la Zona de Enrutadores**

Zona de Routers (ISP)
- En la zona de routers (ISP), debido a los requisitos de conectividad y escalabilidad, se optó por una configuración de protocolos de enrutamiento híbrida, donde:
	- Las interfaces superiores de los routers están configuradas con EIGRP para la comunicación con otros routers en la red superior.
	 - Las interfaces inferiores están configuradas con OSPF para conectar los routers con las intranets.
	 - 
- En los routers ISP_NET e ISP_FL, que poseen interfaces involucradas en ambos protocolos (EIGRP y OSPF), se configuró redistribución de rutas entre ambos protocolos. Esto permite que las redes gestionadas por EIGRP sean accesibles desde las redes OSPF y viceversa, facilitando una integración fluida de los dominios de enrutamiento.

**Configuración de EIGRP para IPv6 en R1_BOG y R2_ESP**

•	En los routers de borde de las intranets, R1_BOG y R2_ESP, se configuró EIGRP para IPv6 en las interfaces que conectan estas intranets a la zona de routers. Esto permite que las redes IPv6 de cada intranet se comuniquen con la zona de routers mediante EIGRP, mejorando la interoperabilidad en la red y facilitando la administración del tráfico IPv6. Además, se eligió EIGRP, basándose en la tabla de las distancias administrativas. [8]

### 3.5 Configuración de Servicios de Red

Se configuraron servicios esenciales para el correcto funcionamiento de la red y la administración de los dispositivos:


* **Servicios de asignación**

En la Intranets, que están configurada exclusivamente con direcciones IPv6, se ha implementado un esquema de direccionamiento que asigna direcciones IPv6 estáticas a dispositivos críticos, como servidores, mientras que el resto de dispositivos utilizan autoconfiguración sin estado (SLAAC) complementada con DHCPv6 Stateless. Esta combinación permite una asignación eficiente y flexible, adaptada a las necesidades de la red. A continuación, se detalla la justificación y configuración de los servicios de red para garantizar una implementación optimizada. Sin embargo debido a las limitaciones encontradas con el simulador, las VLANs Guest e Internal reciben las direcciones del Server_DHCP conectado dentro de la intranet, las demas VLANs tienen configurado los servicios adicionales como DNS, en una pool en el Router. En la Intranet Madrid, al no tener un Server DHCP, se configuraron pool en su Router.
Justificación del Uso de SLAAC con DHCPv6 Stateless
Se ha elegido SLAAC con DHCPv6 Stateless en lugar de otros métodos de asignación debido a varias razones clave:
1.	Simplicidad y Flexibilidad en la Autoconfiguración:
o	SLAAC permite que los dispositivos autoconfiguren sus direcciones IPv6 basándose en el prefijo de red anunciado por el router. Esto reduce la carga administrativa y elimina la necesidad de una configuración manual para cada dispositivo en la red.
o	DHCPv6 Stateless complementa esta autoconfiguración al proporcionar parámetros de configuración adicionales, como las direcciones de servidores DNS, necesarios para la resolución de nombres de dominio y el acceso a servicios web externos. Esta configuración es ideal en un entorno IPv6 que depende de la conectividad entre distintas redes y del uso de nombres de dominio.
2.	Eficiencia en la Administración de Red sin Sobrecarga Centralizada:
o	A diferencia de DHCPv6 Stateful, que requiere que el servidor DHCPv6 asigne y administre cada dirección IP, DHCPv6 Stateless permite a los dispositivos autoconfigurarse sus direcciones y recibir únicamente la configuración adicional necesaria. Esto simplifica la gestión de la red al eliminar la necesidad de monitorear o rastrear cada dirección IP de manera centralizada.
o	Además, la escalabilidad es alta, ya que SLAAC con DHCPv6 Stateless permite que se añadan nuevos dispositivos a la red sin necesidad de configuraciones adicionales en el servidor DHCP.


**Configuración de Servicios en los Dispositivos Requeridos**

Para implementar la asignación eficiente en esta red, se configuran los siguientes servicios en los terminales designados:
1.	Router de Salida o Server0:
o	Configurar el Router de Salida o Server0 para enviar anuncios de router (RA) que contengan el prefijo de red, habilitando SLAAC para que los dispositivos en la red puedan autoconfigurarse sus direcciones IPv6.
o	Configurar DHCPv6 Stateless en Server0 para proporcionar información adicional, como las direcciones de servidores DNS. Esta configuración es crucial para que los dispositivos puedan resolver nombres de dominio y acceder a recursos en otras redes.
2.	Dispositivos Críticos con Direcciones Estáticas:
o	Los dispositivos críticos, como Server0 y otros recursos importantes en la red, deben tener direcciones IPv6 estáticas configuradas manualmente. Esto garantiza que sus direcciones permanezcan constantes y accesibles para el resto de la red.



**Configuración los pools DHCPv6 para cada VLAN.**

**Router R1_BOG**

```
interface FastEthernet0/x
 ipv6 nd other-config-flag
 ipv6 dhcp server dnsVLANs
!
ipv6 dhcp pool dnsVLANs
 dns-server 2001:1200:C16:1::3
```
R2_ESP

```
interface FastEthernet0/x
 ipv6 nd other-config-flag
 ipv6 dhcp server dnsVLANs
!
ipv6 dhcp pool dnsVLANs
 dns-server 2001:1200:C16:1::3
```

* **DNS**: Configurado en el servidor DNS de la DMZ para resolver nombres de dominio internos y facilitar el acceso a servicios mediante nombres en lugar de direcciones IP.

**Configuración DNS**

![DNS](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/DNS.png)

* **HTTP/HTTPS**: Configuración del servidor web en la DMZ para ofrecer servicios web.

**Configuración HTTP/HTTPS**
![imagen](https://github.com/user-attachments/assets/88821781-d4f8-4158-b602-7e8274d6a8b0)

**Configuración SNMP**

```
snmp-server community read RO
snmp-server community write RW
```


### 3.6 Implementación métodos de Migración

Para permitir la coexistencia de IPv4 e IPv6, se aplicaron los siguientes métodos de migración:

* **Tunneling IPv6 sobre IPv4**: Se implementó un túnel para encapsular tráfico IPv6 dentro de paquetes IPv4, asegurando la conectividad entre segmentos IPv6 a través de una red basada en IPv4.Este, se implementó en los enrutadores Dual-Stack que manejaban direccion IPv4 en unas interfaces e IPv6 en otras, en este caso los router ISP_BOG e ISP_ESP.

ISP_BOG

```
interface Tunnel0
 no ip address
 mtu 1476
 ipv6 address 2001:1200:E16:1::1/64
 ipv6 eigrp 100
 tunnel source Serial0/0/1
 tunnel destination 192.0.6.14
 tunnel mode ipv6ip
```
ISP_ESP
```
interface Tunnel0
 no ip address
 mtu 1476
 ipv6 address 2001:1200:E16:1::2/64
 ipv6 eigrp 100
 tunnel source Serial0/0/1
 tunnel destination 192.0.6.1
 tunnel mode ipv6ip
```


### 3.7 Configuración de Seguridad con VPN y ACLs

**Configuración IPsec**

A pesar de que el tunel IPsec, debería ser configurado en los routers que conectan las intranets, es decir, R1 BOG y R2 ESP, algunas limitaciones en el software y la versión del enrutador, hicieron configurarlo en los ISP ESP y BOG que manejan direcciones IPv4. 

ISP_BOG

![IPsec](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/IPsec.png)

ISP_ESP

![imagen](https://github.com/user-attachments/assets/11597c2f-16ea-4f7c-9a3c-f79e5e0c42be)


**Reglas de las ACLs** 

R1_BOG

![ACLs](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/ACLs.png)

R2_ESP

![imagen](https://github.com/user-attachments/assets/5aad51a8-5b6a-4991-a06d-47bd570bf7bb)


Para proteger las comunicaciones entre las intranets y la DMZ, se configuró una VPN basada en IPsec entre los routers de las distintas ubicaciones. Esta configuración asegura que los datos sensibles se transmitan de manera cifrada y autenticada. Adicionalmente, se aplicaron Access Control Lists (ACLs) para restringir el acceso a ciertos servicios, como HTTP,HTTPS y SNMP, según el perfil de usuario y la ubicación en la red [2].

### 3.8  Implementación de la Aplicación de Monitoreo (Tracker)

Se desarrolló e implementó la solución Tracker, una aplicación de monitoreo que permite seguir en tiempo real el estado de los activos informáticos en la red. La aplicación se configuró en tres componentes principales:

* **Tracker App**: Ubicada en PC4 en la Intranet Bogotá, esta aplicación genera y envía datos de temperatura y velocidad del procesador al servidor de monitoreo.
* **Tracker Server**: Ubicado en la DMZ, recibe los datos de la Tracker App y los retransmite al dashboard de monitoreo.
* **Tracker Dashboard**: Ubicado en PC7 en la Intranet Madrid, donde los técnicos pueden visualizar los datos de monitoreo y recibir alertas si las variables superan los límites establecidos.

Las aplicaciones se comunican mediante sockets, lo que permite la transmisión de datos en tiempo real entre los componentes de la solución de monitoreo.

Para esta solución, la mejor opción es utilizar sockets UDP en lugar de sockets TCP por las siguientes razones:

   - Velocidad y Eficiencia: UDP es más rápido que TCP porque es un protocolo sin conexión. En este caso, las mediciones son enviadas cada segundo, por lo que es necesario un sistema rápido y de baja latencia que no necesite establecer y cerrar conexiones constantemente.

- Requerimientos de Seguimiento en Tiempo Real: La pérdida ocasional de un paquete de medición no es crítica para este tipo de aplicación de monitoreo en tiempo real. Como el sistema envía actualizaciones cada segundo, un paquete perdido es reemplazado rápidamente por el siguiente, lo cual hace que UDP sea una opción más adecuada.

- Simetría en la Comunicación: UDP permite que los mensajes se envíen sin necesidad de un estado de conexión continuo, lo cual simplifica la implementación en un sistema que solo envía datos constantemente desde un origen a un destino (de la "Tracker App" al "Tracker Server" y luego al "Tracker Dashboard").



En la sección de verificación se aprecia tanto la configuración como el funcionamiento del Tracker.


## 4. Resultados de Configuración y Verificación

Para confirmar que la configuración de la red cumple con los requisitos del laboratorio, se realizaron diversas pruebas de conectividad, funcionalidad de servicios de red, y verificación de seguridad. A continuación, se presentan los resultados obtenidos y las evidencias correspondientes.

### **4.1 Verificación de Conectividad en la Red**

#### **4.1.1 Pruebas de Conectividad Básica**

Se realizaron pruebas de ping entre dispositivos en la misma VLAN para verificar la segmentación de red y la correcta configuración de las VLANs.

Resultado: Los dispositivos dentro de la misma VLAN se comunican correctamente, confirmando la funcionalidad de la configuración de VLANs.

Evidencia: Ping entre dispositivos dentro de la misma VLAN

![WhatsApp Image 2024-11-14 at 13 35 24_fb88baf5](https://github.com/user-attachments/assets/19d281a1-fae0-481e-9b98-74b9eb3adabe)

![WhatsApp Image 2024-11-14 at 13 35 25_6b22104b](https://github.com/user-attachments/assets/51f5dc9b-a75b-4a7d-8180-3caa9f2615c8)

#### **4.1.2 Pruebas de Conectividad Inter-VLAN**
Para confirmar que el enrutamiento inter-VLAN está funcionando, se realizaron ping entre dispositivos en diferentes VLANs.

Resultado: Los dispositivos en distintas VLANs pueden comunicarse correctamente a través del router, verificando que el enrutamiento inter-VLAN ha sido configurado adecuadamente.

Evidencia: Ping desde dispositivos desde diferentes VLANs

![WhatsApp Image 2024-11-14 at 13 41 22_7bdb62f3](https://github.com/user-attachments/assets/a125713d-fa98-4774-bf45-f7418eb78d58)

![WhatsApp Image 2024-11-14 at 13 41 22_91a48e13](https://github.com/user-attachments/assets/0e26358f-4f3d-4919-b2e4-f7865bb3888e)

#### **4.1.3 Pruebas de Tunneling**

Evidencia: ping a la dirección del túnel.

![imagen](https://github.com/user-attachments/assets/758d7218-37e2-4703-b5b7-760ff2fa1ef7)


### **4.2. Verificación de Servicios de Red**

#### **4.2.1 Verificación del Servicio DHCP**

Se comprobó la asignación automática de direcciones IP a dispositivos en las VLANs configuradas con DHCP.

Resultado: Los dispositivos en las VLANs de invitados e internos reciben direcciones IP dinámicas correctamente desde el servidor DHCP.

Evidencia: Verificación DHCP

![WhatsApp Image 2024-11-14 at 13 42 54_7b3a1e7b](https://github.com/user-attachments/assets/6d82b3b3-e61d-4814-a192-b59bab8554a8)

#### **4.2.2 Verificación del Servicio DNS**

Se utilizó el comando nslookup en dispositivos cliente para comprobar la resolución de nombres de dominio internos.

![Sin título](https://github.com/user-attachments/assets/4927db0f-6ae4-4a49-8d70-d183c7ab7b18)


Resultado: Los nombres de dominio internos se resuelven en las direcciones IP correspondientes, confirmando la configuración correcta del servidor DNS.

#### **4.2.3 Verificación del Servicio HTTP/HTTPS y ACLs para el acceso a los mismos**

Se probó el acceso al servidor web desde dispositivos con permisos de acceso a través de HTTP y HTTPS, según las restricciones configuradas.

Resultado: Los dispositivos autorizados pueden acceder al servidor web como se especifica, confirmando que las restricciones de acceso están funcionando correctamente.

Evidencia: 

Acceder HTTP desde pc interno

![WhatsApp Image 2024-11-14 at 13 46 10_6ec1e92c](https://github.com/user-attachments/assets/3d88f42d-891f-40a9-90ce-3f921619d496)

Acceder HTTPs pc interno

![WhatsApp Image 2024-11-14 at 13 46 37_1ca5d174](https://github.com/user-attachments/assets/7c9a582c-7041-457e-85b9-12a3f30952b0)

Acceder HTTP PC Guest

![WhatsApp Image 2024-11-14 at 13 48 19_6b3af76d](https://github.com/user-attachments/assets/e7993750-a122-4e68-88ef-c2abdc611151)

Acceder HTTPs Guest

![WhatsApp Image 2024-11-14 at 13 49 05_17209db3](https://github.com/user-attachments/assets/1ea394e9-511e-40b8-b182-892159e2653d)

#### **4.2.4 Verificación SNMP**

Evidencia: GET
![imagen](https://github.com/user-attachments/assets/ce666171-f4da-4e18-8ad5-ae2a75088136)

Evidencia: SET

![imagen](https://github.com/user-attachments/assets/41a41800-6939-47df-bffc-1151b2d44e7d)



### **4.3. Verificación de Seguridad**

#### **4.3.1 Verificación de la VPN IPsec**

Se verificó que el tráfico de internet está protegido mediante una VPN basada en IPsec.

![imagen](https://github.com/user-attachments/assets/0ac13ac6-c62c-44a3-8fa2-372d6f4de0b9)

Resultado: El tráfico de datos entre las distintas intranets está cifrado correctamente, asegurando la confidencialidad y autenticidad de la información transmitida.


### **4.4. Verificación de la Solución de Monitoreo (Tracker)**

#### **4.4.1 Prueba de la Aplicación Tracker App**

La Tracker App en PC4 fue configurada para enviar datos de temperatura y velocidad del procesador al Tracker Server en la DMZ.

Resultado: La Tracker App envía los datos de monitoreo en tiempo real al servidor, confirmando su operatividad.

Evidencia: Tracker app, UDP enviando

![WhatsApp Image 2024-11-14 at 13 53 45_468350cb](https://github.com/user-attachments/assets/381654e0-ca99-4041-bc7c-d19061a8843d)

Tracker server recibiendo y enviando 

![imagen](https://github.com/user-attachments/assets/8e99d9cc-0718-446e-8071-6896517d48d1)


PC7 UDP recibiendo

![WhatsApp Image 2024-11-14 at 13 57 42_0bb317ac](https://github.com/user-attachments/assets/5b240e4f-e072-433f-8f98-7ec06caa7951)


## 5. Respuestas a Preguntas Guía del Procedimiento

A continuación, se presentan las respuestas a las preguntas formuladas en la guía del laboratorio, abordando cada tema clave de configuración y análisis en la topología.

1. Esquema de Direccionamiento IPv6 e IPv4

Ir a 3.2 Esquema de direccionamiento IPv4 e IPv6

2. Montaje de la Topología de Red

Ir a 3.1 Diseño de la Topología de Red

3. Configuración de Servicios de Red IPv6 e IPv4

Ir a 3.5 Configuración de Servicios de Red

4. Configuración de Filtros de Paquetes para Acceso Web

Ir a 3.7 Configuración de seguridad por VPN y ACLs

5. Protocolos para Comunicación Intra e Inter VLAN y Enrutamiento

Ir a 3.4 Enrutamiento y comunicación Inter e Intra VLANs

6. Servicios de Migración y Seguridad entre Intranets

Ir a 3.6 Implementación de tunneling para migración
Ir a 3.7 Configuración de seguridad por VPN y ACLs

7. Configuración de SNMP para Gestión de Red

Ir a 3.5 Configuración de Servicios de Red

8. Servicios Adicionales para la Funcionalidad de la Red

En cuanto a servicios adicionales, se implementó un servidor extra en la zona DMZ, con el fin de desarrollar el bono. Su configuración y verificación se presenta aquí y mas adelante se desarrolla.

```
var socket;
var count = 0;

// Variables globales para almacenar los datos recibidos
var temperature = 0;
var frequency = 0;

function setup() {
    socket = new UDPSocket();

    // Al recibir datos por UDP
    socket.onReceive = function(ip, port, data) {
        Serial.println("received from: " + ip + ":" + port + ": " + data);

        // Intentar parsear los datos como JSON
        try {
            var parsedData = JSON.parse(data);
            temperature = parsedData.temperature;
            frequency = parsedData.frequency;
            Serial.println("Datos parseados como JSON: Temperatura = " + temperature + ", Frecuencia = " + frequency);
        } catch (e) {
            // Si falla, asumir que los datos están separados por comas
            var parts = data.split(',');
            if (parts.length >= 2) {
                temperature = parseFloat(parts[0]); // Asegurar que sean números
                frequency = parseFloat(parts[1]);
                Serial.println("Datos parseados como CSV: Temperatura = " + temperature + ", Frecuencia = " + frequency);
            } else {
                Serial.println("Formato de datos no reconocido.");
            }
        }
    };

    // Iniciar el socket UDP en el puerto 9001
    var udpStarted = socket.begin(9001);
    Serial.println("UDP iniciado en el puerto 9001: " + udpStarted);

    // Configurar la ruta principal "/"
    HTTPServer.route("/", function(url, res) {
        console.log("Solicitud recibida para /");

        // Determinar el estado basado en temperatura y frecuencia
        var statusLabel = "";
        if (temperature > 40 && frequency > 3.5) {
            statusLabel = "<p style='color: red; font-weight: bold;'>NIVELES CRITICOS</p>";
        } else {
            statusLabel = "<p style='color: green; font-weight: bold;'>Niveles normales</p>";
        }

        // Respuesta HTML que incluye la metaetiqueta para auto-recargar y el estado crítico
        var htmlContent = "<!DOCTYPE html>" +
            "<html lang='es'>" +
            "<head>" +
            "<meta charset='UTF-8'>" +
            "<title>lrs</title>" + // 
            "<meta http-equiv='refresh' content='1'>" + // Auto-recarga cada 5 segundos
            "<style>" +
            "body { background-color: #e0f7fa; color: #00695c; font-family: 'Arial', sans-serif; display: flex; flex-direction: column; align-items: center; padding: 20px; }" +
            "p { font-size: 1.2rem; margin-top: 10px; }" +
            ".data { margin-top: 30px; }" +
            "</style>" +
            "</head>" +
            "<body>" +
            // <h1> eliminado
            "<p>Luis Ramirez, Rafael Salcedo, Santiago Gutierres</p>" +
            "<div class='data'>" +
            "<p id='temperature'>Temperatura: " + temperature + "</p>" +
            "<p id='frequency'>Frecuencia: " + frequency + "</p>" +
            "</div>" +
            // Etiqueta de estado crítico o normal
            statusLabel +
            "</body>" +
            "</html>";

        // Enviar la respuesta HTML
        res.send(htmlContent);
    });

    // Ruta para proporcionar los datos en formato JSON (opcional si usas auto-recarga)
    HTTPServer.route("/data", function(url, res) {
        res.setHeader('Content-Type', 'application/json'); // Asegurar el tipo de contenido
        var jsonData = JSON.stringify({ temperature: temperature, frequency: frequency });
        Serial.println("Enviando datos JSON: " + jsonData); // Depuración
        res.send(jsonData);
    });

    // Iniciar el servidor en el puerto 80
    var serverStarted = HTTPServer.start(80);
    Serial.println("Servidor HTTP iniciado en el puerto 80: " + serverStarted);
}

function loop() {
    // Aquí puedes agregar código que necesites ejecutar continuamente
}
```

![imagen](https://github.com/user-attachments/assets/0ddb1e46-c75c-419e-bdca-1e93cb53dc21)


9. Solución de Seguimiento de Activos: Tracker

Ir a 4.4 Verificación de la solución de monitoreo (Tracker)

## 6. Retos Presentados y Soluciones

**Compatibilidad de IPv6 en el Switch 2960**

-   Reto: Los switches Cisco 2960 utilizados en la topología no soportan IPv6, lo cual dificultaba la implementación de una red IPv6 completa en las VLANs conectadas a estos dispositivos.
-   Solución: Para abordar esta limitación, se implementaron configuraciones alternativas y se revisaron tutoriales específicos. Un recurso útil fue el video tutorial “[Cisco 2960 IPv6 Workaround](https://www.youtube.com/watch?v=STyTGOW_ils&ab_channel=FaceITNet)” de FaceIT Net, el cual mostró cómo optimizar el flujo de tráfico IPv6 en redes que incluyen switches sin soporte directo para IPv6. 

**Error en SLAAC con DHCPv6 Stateless**

-   Reto: Durante la configuración de SLAAC con DHCPv6 Stateless, los dispositivos en algunas VLANs no obtenían correctamente las configuraciones de direccionamiento y DNS. Esto se debió a una incorrecta configuración de los flags en las interfaces de las VLANs, los cuales deben ser ajustados para que los dispositivos usen SLAAC junto con DHCPv6 Stateless.
-   Solución: Se ajustaron los flags en las interfaces de las VLANs en el router y el MLS para asegurar que los dispositivos pudieran autoconfigurarse con SLAAC y, al mismo tiempo, recibir la configuración adicional de DNS a través de DHCPv6 Stateless. Esto se logró cambiando los flags A (Autonomous) y **O (Other Configuration), permitiendo que SLAAC manejara las direcciones IPv6 y DHCPv6 Stateless proporcionara el resto de la configuración.

**Limitaciones de Cisco Packet Tracer en Programación**

- Reto: Cisco Packet Tracer presenta limitaciones significativas en su apartado de programación, ya que no soporta las versiones más actuales y diversos lenguajes de programación como Python y JavaScript. Además, el IDE interno en el apartado de programación es muy limitado, y la separación de funciones en Cisco hace que la comunicación de ciertos aspectos sea una tarea compleja, sumado a la poca documentación disponible.

- Solución: Para superar estas limitaciones, se recurrió a herramientas externas y se adaptaron las funcionalidades utilizando los lenguajes y versiones compatibles con Cisco Packet Tracer. Se utilizaron scripts básicos y se optimizaron las configuraciones dentro de las restricciones del simulador. Además, se consultaron fuentes externas y se colaboró con la comunidad para encontrar soluciones y compartir conocimientos que ayudaron a implementar las funcionalidades deseadas dentro del entorno limitado de Packet Tracer.

## 7. Bonus: Visualización de Datos en una Página Web

Como parte adicional del laboratorio, se implementó una funcionalidad para representar los datos enviados a través de sockets UDP en una página web accesible desde toda la topología de la red. Esta funcionalidad permite visualizar en tiempo real las variables críticas monitoreadas por la solución Tracker, mejorando la accesibilidad y gestión de la información para los administradores de la red.

### **Descripción de la Implementación**

La implementación consistió en desarrollar una aplicación web que recibe los datos enviados por la Tracker App mediante sockets UDP y los muestra en una interfaz accesible desde cualquier dispositivo conectado a la red. La aplicación web está diseñada para actualizar automáticamente los datos cada segundo, proporcionando una visualización en tiempo real de las variables monitoreadas.

**Descripción del Código de la Aplicación Tracker Web**

A continuación, se detalla el funcionamiento principal del código:

#### **1. Variables Globales**
- `socket`: Objeto que maneja la comunicación UDP.
- `count`: Contador para posibles usos futuros.
- `temperature` y `frequency`: Variables para almacenar los datos recibidos de temperatura y frecuencia.

#### **2. Función `setup()`**
- **Inicialización del Socket UDP**:
  - Se crea un nuevo socket UDP.
  - Se define un manejador para el evento de recepción de datos (`onReceive`), que intenta parsear los datos recibidos como JSON. Si falla, asume que los datos están separados por comas (CSV) y los procesa en consecuencia.
  - Se inicia el socket UDP en el puerto `9001`.

- **Configuración del Servidor HTTP**:
  - **Ruta Principal (`"/"`)**:
    - Genera una página HTML que muestra los valores de temperatura y frecuencia.
    - Incluye una metaetiqueta para auto-recargar la página cada segundo, asegurando la actualización en tiempo real.
    - Dependiendo de los valores recibidos, muestra un mensaje indicando si los niveles son críticos o normales.
  
  - **Ruta de Datos (`"/data"`)**:
    - Proporciona los datos actuales en formato JSON, lo que puede ser útil para integraciones adicionales o consumo por otras aplicaciones.
  
  - Se inicia el servidor HTTP en el puerto `80`.

#### **3. Función `loop()`**
- Actualmente vacía, pero está preparada para incluir código que necesite ejecutarse continuamente si es necesario en futuras implementaciones.

### **Funcionamiento Detallado**

1. **Recepción y Procesamiento de Datos**:
   - Al recibir datos a través del socket UDP, la aplicación intenta parsear los datos como JSON para extraer las variables `temperature` y `frequency`.
   - Si el formato JSON falla, se asume que los datos están en formato CSV y se dividen por comas para extraer los valores numéricos correspondientes.

2. **Generación de la Página Web**:
   - La ruta principal (`"/"`) del servidor HTTP genera una página HTML que muestra los valores de temperatura y frecuencia.
   - Utiliza estilos CSS para mejorar la presentación visual y resaltar el estado de los niveles críticos en rojo o normales en verde.
   - La página se actualiza automáticamente cada segundo mediante la metaetiqueta de auto-recarga, proporcionando una visualización en tiempo real de los datos monitoreados.

3. **Acceso a Datos en Formato JSON**:
   - La ruta `"/data"` permite acceder a los datos actuales en formato JSON, facilitando la integración con otras aplicaciones o servicios que puedan necesitar estos datos para análisis o reportes adicionales.

### **Beneficios de la Implementación**

- **Monitoreo en Tiempo Real**: La actualización automática de la página web permite a los administradores ver los datos más recientes sin necesidad de refrescar manualmente la página.
- **Flexibilidad en el Formato de Datos**: La capacidad de manejar tanto JSON como CSV aumenta la robustez de la aplicación frente a diferentes formatos de envío de datos.
- **Accesibilidad Centralizada**: La interfaz web es accesible desde cualquier dispositivo dentro de la red, lo que facilita el monitoreo y la gestión de los activos de TI desde múltiples ubicaciones.
- **Simplicidad en la Implementación**: El uso de sockets UDP y un servidor HTTP básico permite una implementación eficiente y de baja latencia, adecuada para aplicaciones de monitoreo en tiempo real.


## 8. Trabajo en equipo
Desde las actas de reunión, se establecieron los roles que cumpliría cada uno en el desarrollo del proyecto. Sin embargo, se reiteran aquí.

**Santiago Gutiérrez:**
- Desarrollo de las VLANs en las intranets Bogotá y Madrid
- Desarrollo Wiki

**Rafael Salcedo:**
- Desarrollo comunicación Inter e Intra VLANs
- Desarrollo enrutamiento, tunneling, VPN

**Luis Ramírez:**
- Desarrollo Servidores, Servicios de red. (HTTP,DNS)
- Desarrollo Tracker App, server, dashboard.
- Desarrollo Bonus.



## 9. Conclusiones

La implementación de una red dual-stack IPv4/IPv6 para el laboratorio de coexistencia de protocolos demostró ser una experiencia integral en el diseño, configuración y administración de una infraestructura de red moderna. A continuación, se presentan las conclusiones clave obtenidas durante el desarrollo del proyecto:

1. Coexistencia de IPv4 e IPv6
La configuración de una red dual-stack mostró cómo ambos protocolos pueden operar en paralelo, garantizando la continuidad de los servicios en redes que todavía dependen de IPv4, mientras se facilita una transición gradual hacia IPv6. El uso de Dual Stack y Tunneling probó ser efectivo para asegurar la interoperabilidad entre dispositivos en redes distintas, mejorando la flexibilidad y escalabilidad de la red.

2. Gestión y Automatización de Servicios
La implementación de servicios de red como DHCP, DNS y HTTP permitió una administración eficiente y automatizada de las direcciones IP y la resolución de nombres, simplificando la conectividad para los usuarios en la red. Estas configuraciones reafirmaron la importancia de los servicios de red como elementos esenciales en entornos empresariales de mediana escala.

3. Seguridad y Control de Acceso en Redes Corporativas
La configuración de ACLs y VPN con IPsec garantizó la seguridad de la red al restringir el acceso a los recursos según el perfil de usuario y la ubicación. Estas medidas de seguridad demostraron ser esenciales para proteger los datos sensibles y mantener el control sobre las conexiones entrantes y salientes en un entorno empresarial.

4. Monitoreo y Mantenimiento de Activos en Tiempo Real
La solución de monitoreo Tracker evidenció el valor de contar con sistemas de supervisión en tiempo real para los activos informáticos críticos. La capacidad de recibir alertas en tiempo real y visualizar métricas clave permitió a los administradores de red mantener un control constante sobre el estado de los dispositivos, mejorando la respuesta ante posibles fallos o sobrecargas.

5. Resolución de Problemas y Adaptabilidad en Configuraciones de Red Complejas
Los retos enfrentados, como la configuración de túneles y VPN, y los ajustes en las reglas de ACLs, pusieron a prueba las habilidades de resolución de problemas en un entorno de red complejo. La experiencia adquirida refuerza la importancia de realizar diagnósticos detallados y ajustes precisos para resolver problemas de compatibilidad y conectividad.

6. Preparación para la Migración a IPv6
Este laboratorio demuestra la importancia de la migración progresiva a IPv6 en redes empresariales. La implementación de IPv6 y la comprensión de sus configuraciones y protocolos facilitarán la adopción futura del protocolo, garantizando la compatibilidad con el creciente número de dispositivos que requieren direcciones únicas en redes globales.





































## Referencias 
[1] Cisco Systems, “IPv6 Configuration Guide, Cisco IOS Release,” 2024. [Online]. Available: https://www.cisco.com/c/en/us/td/docs/ios/ipv6/configuration/guide/ip6_cg.pdf

[2] Cisco Systems, “Implementing VPNs with IPsec and SSL,” Cisco Documentation, 2024. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/security-vpn

[3] J. F. Kurose and K. W. Ross, Computer Networking: A Top-Down Approach, 7th ed. Pearson, 2017.

[4] Cisco Systems, “Understanding and Configuring Access Control Lists (ACLs),” Cisco Documentation, 2024. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/security

[5] A. Tanenbaum and D. Wetherall, Computer Networks, 5th ed. Prentice Hall, 2011.

[6] A. Tanenbaum and D. Wetherall, Computer Networks, 5th ed., Prentice Hall, 2011.

[7] Juan M. Aranda. Slides. Disponible en OneNote.

8] Cisco Systems, "Administrative Distance in Cisco Routers," Cisco Documentation, 2024. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html
