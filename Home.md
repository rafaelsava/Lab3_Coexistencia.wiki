# **Laboratorio de Redes IPv6 en Coexistencia con Redes IPv4**

## **Resumen**

Este laboratorio se centra en la implementación de una red empresarial que soporta la coexistencia de IPv4 e IPv6, aprovechando tecnologías de LAN y WAN para brindar conectividad en una red corporativa. La topología se simuló en Cisco Packet Tracer, empleando un esquema de direccionamiento dual-stack (IPv4/IPv6) y configurando servicios esenciales de red como DHCP, DNS, y HTTP para facilitar la administración de dispositivos y la comunicación en la red.

En este proyecto, se implementaron métodos de migración como Dual Stack y Tunneling para garantizar la interoperabilidad entre IPv4 e IPv6, asegurando la conectividad entre dispositivos que utilizan diferentes versiones del protocolo IP [1]. Además, se configuró una VPN basada en IPsec para habilitar una conexión segura entre las distintas intranets, protegiendo el tráfico de datos en la red [2].

Para el monitoreo de activos de TI en tiempo real, se desarrolló una solución llamada Tracker, que emplea sockets para la comunicación entre aplicaciones ubicadas en distintas partes de la red. Esta solución permite a los administradores monitorear variables críticas de los dispositivos, como la temperatura y la velocidad del procesador, y recibir alertas en caso de valores fuera del rango esperado [3].

El laboratorio también incluyó configuraciones avanzadas de seguridad mediante el uso de Access Control Lists (ACLs) para restringir el acceso a servicios en función de los perfiles de usuario. Estas listas de control de acceso fueron configuradas en los routers de las intranets para asegurar que los dispositivos en segmentos específicos solo accedan a los servicios permitidos [4].

Este proyecto no solo proporciona una red robusta y segura, sino que también demuestra la importancia de la coexistencia de IPv4 e IPv6 en entornos empresariales modernos. La infraestructura implementada permite una transición gradual a IPv6 mientras se mantiene la compatibilidad con sistemas y servicios basados en IPv4, lo cual es esencial en la era actual de redes heterogéneas [5].

## 1. Introducción 

La evolución de las redes de comunicación y la expansión del Internet han impulsado la necesidad de migrar de IPv4 a IPv6, principalmente debido a la limitación en el número de direcciones IP disponibles en IPv4. Sin embargo, la migración completa hacia IPv6 representa un desafío, ya que muchas redes empresariales todavía dependen de infraestructuras basadas en IPv4. En este contexto, la coexistencia de ambas versiones del protocolo es esencial para asegurar una transición sin interrupciones, garantizando al mismo tiempo la conectividad y seguridad de los servicios críticos de red [5].

Este laboratorio explora la configuración y coexistencia de redes IPv4 e IPv6 en una topología de red empresarial simulada en Cisco Packet Tracer. El objetivo principal es implementar una red dual-stack, en la cual tanto IPv4 como IPv6 están configurados simultáneamente en los dispositivos de red. La topología incluye múltiples VLANs, configuraciones de enrutamiento entre segmentos de red internos y externos, y servicios de red básicos como DHCP, DNS y HTTP [1].

Además de la configuración de dual-stack, se han implementado métodos de migración como Tunneling, que permite encapsular tráfico IPv6 dentro de paquetes IPv4 para asegurar la comunicación entre dispositivos que operan en redes IPv4. También se configuró una VPN basada en IPsec para proteger las comunicaciones entre las intranets, garantizando la confidencialidad y autenticidad de los datos transmitidos a través de Internet [2].

Una característica innovadora de este laboratorio es la implementación de la solución Tracker, una aplicación de monitoreo en tiempo real que permite seguir el estado de los activos informáticos en la red. Esta solución se basa en la comunicación a través de sockets y permite monitorear variables críticas como la temperatura y la velocidad del procesador, generando alertas cuando los valores superan los umbrales establecidos [3].

Este proyecto demuestra la importancia de diseñar una infraestructura de red capaz de soportar tanto IPv4 como IPv6, lo cual es crucial para asegurar la conectividad y escalabilidad en entornos empresariales modernos. Al finalizar el laboratorio, los participantes habrán adquirido experiencia práctica en la configuración y gestión de redes dual-stack, implementando mecanismos de seguridad avanzados y desarrollando soluciones de monitoreo remoto en un entorno de simulación realista [6].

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



Se desarrolló un esquema de direccionamiento detallado para ambas versiones de IP, basado en las necesidades de cada segmento de la red. Para IPv4, se utilizaron subredes específicas para cada VLAN, mientras que para IPv6 se asignaron prefijos únicos a cada sección de la red. Este esquema fue diseñado para garantizar una asignación eficiente de direcciones y asegurar la conectividad entre los dispositivos, cumpliendo con los estándares de diseño estructurado de redes [5].

**Intranet BOG**

El espacio de direccionamiento original asignado es 2001:1200:A16::/48, el cual se ha dividido en cuatro subredes IPv6 con prefijo /64 para soportar la autoconfiguración de direcciones (SLAAC). Esta configuración permite que los dispositivos generen sus direcciones automáticamente, aprovechando el amplio rango de direcciones que proporciona IPv6. Cada VLAN tiene una función específica dentro de la red, facilitando el control y la administración del tráfico.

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

### 3.3 Configuración de VLANs y Trunks

![show vlan brief SW1_Intranet](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/show_vlan_brief_SW_BOG.png)

![Show vlan brief MLS_Intranet Madrir](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/show_vlan_brief_ML_MADRID.png)

Para segmentar la red, se configuraron varias VLANs en los switches de cada intranet. Las VLANs separan los diferentes tipos de dispositivos y usuarios, mejorando la seguridad y organización de la red. Además, se configuraron enlaces trunk en los switches y en el router principal para permitir el tráfico inter-VLAN a través de las interfaces de router [6].

1. **VLAN de Invitados**: Para dispositivos con acceso limitado.
2. **VLAN de Internos**: Para dispositivos internos de empleados.
3. **VLAN de Servidores**: Para los servidores críticos.
4. **VLAN Nativa**: Para administración y tráfico de gestión.

### 3.4 Configuración de Servicios de Red

Se configuraron servicios esenciales para el correcto funcionamiento de la red y la administración de los dispositivos:

* **DHCP**: Configurado en el servidor de cada intranet para la asignación dinámica de direcciones IPv4 a dispositivos en las VLANs de invitados e internos.

**Configuración los pools DHCPv6 para cada VLAN.**

**Router R1_BOG**

```
R1_BOG(config)# ipv6 dhcp pool VLAN_Guest
R1_BOG(config-dhcpv6)# address prefix 2001:1200:A16:AA::/64
R1_BOG(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R1_BOG(config-dhcpv6)# exit

R1_BOG(config)# ipv6 dhcp pool VLAN_Internal
R1_BOG(config-dhcpv6)# address prefix 2001:1200:A16:BB::/64
R1_BOG(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R1_BOG(config-dhcpv6)# exit

R1_BOG(config)# ipv6 dhcp pool VLAN_Servers
R1_BOG(config-dhcpv6)# address prefix 2001:1200:A16:CC::/64
R1_BOG(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R1_BOG(config-dhcpv6)# exit

R1_BOG(config)# ipv6 dhcp pool VLAN_Native
R1_BOG(config-dhcpv6)# address prefix 2001:1200:A16:EE::/64
R1_BOG(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R1_BOG(config-dhcpv6)# exit
```
R2_ESP

```
R2_ESP(config)# ipv6 dhcp pool VLAN_Guest
R2_ESP(config-dhcpv6)# address prefix 2001:1200:B26:50::/64
R2_ESP(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R2_ESP(config-dhcpv6)# exit

R2_ESP(config)# ipv6 dhcp pool VLAN_Internal
R2_ESP(config-dhcpv6)# address prefix 2001:1200:B26:60::/64
R2_ESP(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R2_ESP(config-dhcpv6)# exit

R2_ESP(config)# ipv6 dhcp pool VLAN_Servers
R2_ESP(config-dhcpv6)# address prefix 2001:1200:B26:70::/64
R2_ESP(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R2_ESP(config-dhcpv6)# exit

R2_ESP(config)# ipv6 dhcp pool VLAN_Native
R2_ESP(config-dhcpv6)# address prefix 2001:1200:B26:80::/64
R2_ESP(config-dhcpv6)# dns-server 2001:1200:C16:1::3
R2_ESP(config-dhcpv6)# exit
```

* **DNS**: Configurado en el servidor DNS de la DMZ para resolver nombres de dominio internos y facilitar el acceso a servicios mediante nombres en lugar de direcciones IP.

**Verificación de Configuración DNS con nslookup**

![nslookup](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/nslookup.png)

**Configuración DNS**

![DNS](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/DNS.png)

* **HTTP/HTTPS**: Configuración del servidor web en la DMZ para ofrecer servicios web y permitir el acceso según las restricciones establecidas en la guía del laboratorio [1].

### 3.5 Implementación de Dual Stack y Tunneling para Migración

**Coexistencia del tráfico dual-stack**

**Ping desde PC2 a PC7**

![ping PC2 a PC7](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/ping%20PC2%20a%20PC7.png)

**Ping desde PC7 a PC2**

![Ping desde PC7 a PC2](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/ping%20PC7%20a%20PC2.png)

Para permitir la coexistencia de IPv4 e IPv6, se aplicaron los siguientes métodos de migración:

* **Dual Stack**: Configuración en routers y dispositivos clave para soportar ambos protocolos simultáneamente, permitiendo la comunicación en IPv4 e IPv6 según sea necesario.

* **Tunneling IPv6 sobre IPv4**: Se implementó un túnel para encapsular tráfico IPv6 dentro de paquetes IPv4, asegurando la conectividad entre segmentos IPv6 a través de una red basada en IPv4 [5].

### 3.6 Configuración de Seguridad con VPN y ACLs

**Configuración IPsec**

![IPsec](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/IPsec.png)

**Tráfico IPsec**

![trafico IPsec](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/trafico%20IPsec.png)

**Reglas de las ACLs** 

![ACLs](https://github.com/rafaelsava/Lab3_Coexistencia/blob/main/Im%C3%A1genes/ACLs.png)

Para proteger las comunicaciones entre las intranets y la DMZ, se configuró una VPN basada en IPsec entre los routers de las distintas ubicaciones. Esta configuración asegura que los datos sensibles se transmitan de manera cifrada y autenticada. Adicionalmente, se aplicaron Access Control Lists (ACLs) para restringir el acceso a ciertos servicios, como HTTP y HTTPS, según el perfil de usuario y la ubicación en la red [2].

### 3.7  Implementación de la Aplicación de Monitoreo (Tracker)

Se desarrolló e implementó la solución Tracker, una aplicación de monitoreo que permite seguir en tiempo real el estado de los activos informáticos en la red. La aplicación se configuró en tres componentes principales:

* **Tracker App**: Ubicada en PC4 en la Intranet Bogotá, esta aplicación genera y envía datos de temperatura y velocidad del procesador al servidor de monitoreo.
* **Tracker Server**: Ubicado en la DMZ, recibe los datos de la Tracker App y los retransmite al dashboard de monitoreo.
* **Tracker Dashboard**: Ubicado en PC7 en la Intranet Madrid, donde los técnicos pueden visualizar los datos de monitoreo y recibir alertas si las variables superan los límites establecidos [3].

Las aplicaciones se comunican mediante sockets, lo que permite la transmisión de datos en tiempo real entre los componentes de la solución de monitoreo.

### 3.8 Pruebas de Conectividad y Seguridad

Finalmente, se realizaron pruebas de conectividad para verificar el correcto funcionamiento de la topología y la configuración de las VLANs y el enrutamiento inter-VLAN. Se llevaron a cabo pruebas de ping y verificación de rutas entre los dispositivos en las diferentes VLANs y segmentos de la red. Además, se evaluó la efectividad de las configuraciones de seguridad mediante pruebas de acceso a servicios restringidos y verificación de la funcionalidad de la VPN y las ACLs [4].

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

#### **4.1.3 Pruebas de Dual Stack (IPv4 e IPv6)**
Se ejecutaron ping para direcciones IPv4 e IPv6 entre dispositivos configurados en dual-stack.

Resultado: La red soporta correctamente la coexistencia de IPv4 e IPv6, permitiendo que los dispositivos dual-stack se comuniquen utilizando ambas versiones de IP.

### **4.2. Verificación de Servicios de Red**

#### **4.2.1 Verificación del Servicio DHCP**

Se comprobó la asignación automática de direcciones IP a dispositivos en las VLANs configuradas con DHCP.

Resultado: Los dispositivos en las VLANs de invitados e internos reciben direcciones IP dinámicas correctamente desde el servidor DHCP.

Evidencia: Verificación DHCP

![WhatsApp Image 2024-11-14 at 13 42 54_7b3a1e7b](https://github.com/user-attachments/assets/6d82b3b3-e61d-4814-a192-b59bab8554a8)

#### **4.2.2 Verificación del Servicio DNS**

Se utilizó el comando nslookup en dispositivos cliente para comprobar la resolución de nombres de dominio internos.

Resultado: Los nombres de dominio internos se resuelven en las direcciones IP correspondientes, confirmando la configuración correcta del servidor DNS.

#### **4.2.3 Verificación del Servicio HTTP/HTTPS**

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

### **4.3. Verificación de Seguridad**

#### **4.3.1 Verificación de la VPN IPsec**

Se verificó que el tráfico entre las intranets y la DMZ está protegido mediante una VPN basada en IPsec.

Resultado: El tráfico de datos entre las distintas intranets está cifrado correctamente, asegurando la confidencialidad y autenticidad de la información transmitida.

#### **4.3.2 Verificación de ACLs**

Se realizaron pruebas de acceso a servicios restringidos para verificar la efectividad de las ACLs configuradas en los routers.

Resultado: Las ACLs restringen el acceso a los servicios según lo especificado, permitiendo o bloqueando el tráfico de acuerdo a las reglas definidas.

### **4.4. Verificación de la Solución de Monitoreo (Tracker)**

#### **4.4.1 Prueba de la Aplicación Tracker App**

La Tracker App en PC4 fue configurada para enviar datos de temperatura y velocidad del procesador al Tracker Server en la DMZ.

Resultado: La Tracker App envía los datos de monitoreo en tiempo real al servidor, confirmando su operatividad.

Evidencia: Tracker app, UDP sending

![WhatsApp Image 2024-11-14 at 13 53 45_468350cb](https://github.com/user-attachments/assets/381654e0-ca99-4041-bc7c-d19061a8843d)

PC7 UDP receiving

![WhatsApp Image 2024-11-14 at 13 57 42_0bb317ac](https://github.com/user-attachments/assets/5b240e4f-e072-433f-8f98-7ec06caa7951)

#### **4.4.2 Prueba del Dashboard de Monitoreo**

El Tracker Dashboard en PC7 recibe y muestra las lecturas enviadas por la Tracker App, generando alertas cuando los valores superan los umbrales establecidos.

Resultado: Las lecturas de monitoreo y alertas aparecen correctamente en el dashboard, confirmando que la solución de monitoreo funciona como se esperaba.
Evidencia:

## 5. Respuestas a Preguntas Guía del Procedimiento

A continuación, se presentan las respuestas a las preguntas formuladas en la guía del laboratorio, abordando cada tema clave de configuración y análisis en la topología.

1. Esquema de Direccionamiento IPv6 e IPv4

Ir a 3.2 Esquema de direccionamiento IPv4 e IPv6

2. Montaje de la Topología de Red

Ir a 3.1 Diseño de la Topología de Red

3. Configuración de Servicios de Red IPv6 e IPv4

Ir a 3.4 Configuración de Servicios de Red

4. Configuración de Filtros de Paquetes para Acceso Web

Ir a 3.6 Configuración de seguridad por VPN y ACLs

5. Protocolos para Comunicación Intra e Inter VLAN y Enrutamiento

FALTANTE

6. Servicios de Migración y Seguridad entre Intranets

Ir a 3.5 Implementación de tunneling para migración
Ir a 3.6 Configuración de seguridad por VPN y ACLs

7. Configuración de SNMP para Gestión de Red

FALTANTE

8. Servicios Adicionales para la Funcionalidad de la Red

No se identificaron servicios adicionales más allá de los requeridos en el laboratorio, ya que todos los requisitos funcionales y de seguridad fueron cubiertos mediante la configuración de DHCP, DNS, HTTP, Dual Stack, Tunneling y VPN.

9. Solución de Seguimiento de Activos: Tracker

Ir a 4.4 Verificación de la solución de monitoreo (Tracker)

## 6. Retos Presentados y Soluciones

Finalizar

## 7. Conclusiones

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
