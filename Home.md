# Laboratorio de Redes IPv6 en Coexistencia con Redes IPv4

## Resumen
Este laboratorio se centra en la implementación de una red empresarial que soporta la coexistencia de IPv4 e IPv6, aprovechando tecnologías de LAN y WAN para brindar conectividad en una red corporativa. La topología se simuló en Cisco Packet Tracer, empleando un esquema de direccionamiento dual-stack (IPv4/IPv6) y configurando servicios esenciales de red como DHCP, DNS, y HTTP para facilitar la administración de dispositivos y la comunicación en la red.

En este proyecto, se implementaron métodos de migración como Dual Stack y Tunneling para garantizar la interoperabilidad entre IPv4 e IPv6, asegurando la conectividad entre dispositivos que utilizan diferentes versiones del protocolo IP [1]. Además, se configuró una VPN basada en IPsec para habilitar una conexión segura entre las distintas intranets, protegiendo el tráfico de datos en la red [2].

Para el monitoreo de activos de TI en tiempo real, se desarrolló una solución llamada Tracker, que emplea sockets para la comunicación entre aplicaciones ubicadas en distintas partes de la red. Esta solución permite a los administradores monitorear variables críticas de los dispositivos, como la temperatura y la velocidad del procesador, y recibir alertas en caso de valores fuera del rango esperado [3].

El laboratorio también incluyó configuraciones avanzadas de seguridad mediante el uso de Access Control Lists (ACLs) para restringir el acceso a servicios en función de los perfiles de usuario. Estas listas de control de acceso fueron configuradas en los routers de las intranets para asegurar que los dispositivos en segmentos específicos solo accedan a los servicios permitidos [4].

Este proyecto no solo proporciona una red robusta y segura, sino que también demuestra la importancia de la coexistencia de IPv4 e IPv6 en entornos empresariales modernos. La infraestructura implementada permite una transición gradual a IPv6 mientras se mantiene la compatibilidad con sistemas y servicios basados en IPv4, lo cual es esencial en la era actual de redes heterogéneas [5].


## Referencias 
[1] Cisco Systems, “IPv6 Configuration Guide, Cisco IOS Release,” 2024. [Online]. Available: https://www.cisco.com/c/en/us/td/docs/ios/ipv6/configuration/guide/ip6_cg.pdf

[2] Cisco Systems, “Implementing VPNs with IPsec and SSL,” Cisco Documentation, 2024. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/security-vpn

[3] J. F. Kurose and K. W. Ross, Computer Networking: A Top-Down Approach, 7th ed. Pearson, 2017.

[4] Cisco Systems, “Understanding and Configuring Access Control Lists (ACLs),” Cisco Documentation, 2024. [Online]. Available: https://www.cisco.com/c/en/us/support/docs/security

[5] A. Tanenbaum and D. Wetherall, Computer Networks, 5th ed. Prentice Hall, 2011.