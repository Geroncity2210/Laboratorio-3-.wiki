Respuestas a las preguntas formuladas en la sección de procedimiento`

## 3) ¿Qué método(s) de asignación se debe(n) configurar? ¿En qué terminales se deben configurar los servicios requeridos? 
### Asignación Estática:
Este método es adecuado para dispositivos de red y servidores que requieren direcciones IP fijas para una acceso confiable y consistente. En esta topología, la asignación estática deberá aplicarse a:

-**Routers** (2811 en la redes ISP y las intranets).

-**Switch Multicapa** (MLSV)** en la intranet Madrid.

-**Servidores** en la DMZ, como el Servidor Web, Servidor DNS y el Tracker Server.

La asignación estática permite a estos dispositivos mantener direcciones IP constantes, facilitando la configuración de rutas y políticas de seguridad.

### Asignación Dinámica mediante DCHP:
Para simplificar la gestión de direcciones IP de dispositivos finales como PC y dispositivos en las VLANs, se puede implementar un servidor DHCP. Este debería configurarse para asignar direcciones IPv4 en:

-**Intranet Bogotá (BOG):** PCs y printers en las VLANs definidas.

-**Intranet Madrid (MAD):** PCs y printers en las VLANs respectivas.

Para IPv6, se puede usar SLAAC (Stateless Address Autoconfiguration) o un servidor DCHPv6 o ambas. En este caso usaremos ambos para la configuración:

-**SLAAC** puede ser suficiente en entornos donde no se requieren configuraciones adicionales de DNS.

-**DCHPv6** es preferible si se necesita proporcionar configuraciones adicionales como el servidor DNS.

### Método de SLAAC para IPv6:
SLAAC (Autoconfiguración sin estado) es una opción viable para los dispositivos finales en redes IPv6, permitiendo que los PCs generen automáticamente sus direcciones en función del prefijo de red anunciado por los routers.

Es importante configurar los routers en las intranets BOG y MAD para enviar anuncios de prefijo que habiliten la autoconfiguración de IPv6 en los dispositivos finales de esas redes. [1]


## Access Lists. ¿Dónde se deben ubicar los ACLs? 
### Acceso desde la Intranet Bogotá
Usuarios Regulares: Deben acceder al servidor web a través del puerto HTTPS (443) y no por HTTP (80).

-**Configuración:** Crear una ACL que permita el tráfico desde las direcciones IP de los usuarios regulares de la Intranet Bogotá hacia el servidor web solo a través del puerto 443.

-**Ubicación de la ACL:** En la interfaz de salida del router de la Intranet Bogotá o el multilayer switch (MLSW) que conecta con la DMZ.

Usuarios Invitados: Solo deben acceder al servidor web por HTTP (puerto 80) y no por HTTPS (puerto 443).

-**Configuración:** Crear una ACL que permita el tráfico desde las direcciones IP de los usuarios invitados hacia el servidor web solo a través del puerto 80 y deniegue el acceso al puerto 443.

-**Ubicación de la ACL:** En la interfaz de salida del router de la Intranet Bogotá o el multilayer switch (MLSW).

### Acceso desde la Intranet Madrid:

Usuarios Invitados: Deben estar restringidos al acceso por HTTP (puerto 80) y no tener acceso por HTTPS (puerto 443).

-**Configuración:** Crear una ACL que permita el acceso desde las direcciones IP de los usuarios invitados de la Intranet Madrid hacia el servidor web únicamente a través del puerto 80 y bloquee el puerto 443.

-**Ubicación de la ACL:** En la interfaz de salida del router o multilayer switch de la Intranet Madrid que conecta con la DMZ.

Usuarios de la Empresa: Deben acceder al servidor web exclusivamente a través de HTTPS (puerto 443).

-**Configuración:** Crear una ACL que permita el tráfico desde las direcciones IP de los usuarios de la empresa en la Intranet Madrid al servidor web solo a través del puerto 443.
-**Ubicación de la ACL:** En la interfaz de salida del router o multilayer switch de la Intranet Madrid.


En este caso, el ACLs se encontrara ubicado en el R1_BOG

![image](https://github.com/user-attachments/assets/10c47e4e-62a3-46f0-a146-c6a52c1b0aef)

## Tunneling VPN con IPsec ¿Dónde se deben configurar?
En ISP_BOG e ISP_ESP, pues del uno al otro comienza el túnel que evita la zona IPv4 de la zona ISP [2]

![image](https://github.com/user-attachments/assets/fb319254-4b6d-4f53-a813-b0b40c79d9ef)

## ¿Qué servicio debe configurar para denegar el uso de SNMP a las demás VLANs?

Cuando se trata sobre el servidor ubicado en la zona muerte el Access list esta en el Router de Bogotá, para el protocolo SNMP y la VPN utilizada en tuneling el Access list debe estar ubicado en ambos Router, como en el de España y Bogotá [3]

Router Bogota
![image](https://github.com/user-attachments/assets/d148fc63-1a30-4754-9fe7-f87b89126f97)

Router España
![image](https://github.com/user-attachments/assets/d83a3b1b-8d87-457a-a844-a899200a6de5)
