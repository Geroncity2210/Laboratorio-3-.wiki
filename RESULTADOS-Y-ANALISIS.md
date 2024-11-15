### 2. Proceso de montaje, configuración y validación de protocolos y servicios de red
Montaje y Configuración:

-Montaje físico y lógico:
Conectar los dispositivos (routers, switches y PCs) de acuerdo con el diseño de la red.
Asignar interfaces en routers y switches según el esquema de direccionamiento previamente establecido.
Configuración de los protocolos y servicios:
DHCP: Configurar el servidor DHCP en los routers para la asignación dinámica de direcciones IP dentro de los rangos de subredes de cada VLAN.
Rutas estáticas o dinámicas: Configurar rutas estáticas entre las subredes o usar un protocolo de enrutamiento como OSPF para una red más grande.
VLANs: Configurar VLANs en los switches y asegurarse de que los puertos de cada dispositivo estén asignados correctamente.
DNS: Configurar un servidor DNS para resolver nombres de dominio en direcciones IP dentro de la red.
Validación:

-Verificar la conectividad mediante comandos ping y traceroute.
Validar que los dispositivos pueden obtener direcciones IP de manera automática si están configurados para usar DHCP.
Validar que las rutas entre subredes funcionan correctamente utilizando ping entre hosts de diferentes subredes.
Comprobar que el servidor DNS está resolviendo correctamente los nombres de dominio.

### 3. Evaluación del flujo bidireccional de datos (Tracker App - Tracker Replay - Tracker Dashboard)
Proceso de flujo de datos:

-Tracker App: La aplicación cliente (Tracker App) envía datos de seguimiento al servidor, utilizando un protocolo de comunicación como HTTP o MQTT.
Tracker Replay: El servidor “Tracker Replay” recibe los datos, los procesa y los guarda o transmite a otros componentes del sistema.
Tracker Dashboard: La aplicación final “Tracker Dashboard” obtiene los datos procesados y muestra el estado o la ubicación del paciente en tiempo real.
Capturas y Análisis:

-En Cisco Packet Tracer, se puede utilizar el filtro de paquetes para capturar las solicitudes HTTP entre la aplicación y los servidores.
Evaluar las respuestas de las solicitudes, tanto en la transmisión como en la recepción, para asegurar que los datos se están transmitiendo correctamente entre las tres aplicaciones.
Justificación:

-Verificar el tipo de tráfico (por ejemplo, HTTP o TCP) y los puertos utilizados.
Confirmar que los datos se transmiten correctamente y que las aplicaciones reciben las respuestas adecuadas.

### 4. Explicación del flujo bidireccional de mensajes SNMP
Flujo de Mensajes SNMP:

-Get: El gestor SNMP realiza una consulta a un dispositivo utilizando la operación GET para obtener el valor de una variable en la MIB, como el estado de una interfaz de red.
-Set: El gestor SNMP también puede usar el comando SET para cambiar el valor de una variable en la MIB, como la configuración de un puerto de un switch (habilitar/deshabilitar).
TRAP: Los dispositivos de red también pueden enviar mensajes TRAP para notificar eventos importantes al gestor SNMP, como la caída de una interfaz.
Capturas y Análisis:

-En Cisco Packet Tracer, se puede capturar el tráfico SNMP utilizando el filtro de paquetes para ver los mensajes GET y SET que intercambian los dispositivos gestionados.
Confirmar que las variables MIB están siendo leídas y modificadas correctamente por el gestor SNMP.
Justificación:

-Verificar que los valores de las variables MIB se corresponden con las configuraciones deseadas.
Asegurar que la respuesta al GET es la esperada y que las configuraciones se aplican correctamente con el SET.