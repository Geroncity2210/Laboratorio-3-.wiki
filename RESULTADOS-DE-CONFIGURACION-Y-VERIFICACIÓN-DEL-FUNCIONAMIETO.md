El Simple Network Management Protocol (SNMP) es un protocolo de red utilizado para la gestión y monitoreo de dispositivos en una red. Es ampliamente utilizado en entornos de redes para recolectar información sobre el rendimiento, la salud y el estado de los dispositivos, como routers, switches, servidores y otros equipos de red.

## Características principales de SNMP:
Modelo de comunicación basado en agente-servidor:

Agente: Es un software que se ejecuta en el dispositivo de red (por ejemplo, un router o un switch) y que recopila información sobre el estado del dispositivo. El agente puede enviar notificaciones al sistema de gestión cuando ocurren ciertos eventos.
Gestor (Manager): Es el software o herramienta que recopila la información de los agentes en los dispositivos de la red. El gestor puede ser un programa dedicado o una herramienta de monitoreo.
Estructura de datos:

SNMP utiliza una Base de Información de Gestión (MIB), que es un conjunto de objetos de información que se pueden gestionar en dispositivos de red. Estos objetos pueden ser configuraciones, estadísticas de tráfico, estados de interfaces, entre otros.
La MIB se organiza en una jerarquía similar a un árbol, donde cada objeto tiene un identificador único.
Operaciones básicas: SNMP define varias operaciones que el gestor puede realizar sobre los agentes:

GET: El gestor solicita información de un agente.
SET: El gestor configura un valor en un agente.
TRAP: El agente envía notificaciones o alarmas al gestor cuando ocurren eventos específicos (por ejemplo, un fallo de un dispositivo).
GETNEXT: Similar a GET, pero se utiliza para obtener información de la siguiente entrada en la MIB.
GETBULK: Permite recuperar grandes cantidades de datos de la MIB en una sola solicitud.
Versiones de SNMP:

SNMPv1: La versión original y más simple, con pocos mecanismos de seguridad.
SNMPv2c: Mejora respecto a SNMPv1, con más capacidades y mejor manejo de errores, pero sigue teniendo una seguridad limitada.
SNMPv3: Introduce autenticación y cifrado, lo que mejora la seguridad en la gestión de dispositivos.
Aplicación de SNMP en la parte de "Configuración y Verificación" del laboratorio:
En un laboratorio de redes, SNMP puede ser utilizado para:

### Configuración de dispositivos:

A través del comando SNMP SET, se pueden cambiar configuraciones en dispositivos de red, como la configuración de interfaces o parámetros de tráfico.
Por ejemplo, configurar límites de tráfico, habilitar o deshabilitar interfaces de red, o modificar configuraciones de seguridad de los dispositivos gestionados.
Verificación de configuraciones:

Con SNMP GET, se puede verificar el estado de los dispositivos de red después de haber realizado configuraciones. Esto incluye obtener información sobre las interfaces de red, las métricas de rendimiento, los errores y más.
El GETNEXT también puede ser útil para examinar las configuraciones de forma continua y verificar que los dispositivos se comporten como se espera.
Monitoreo en tiempo real:

SNMP permite monitorear dispositivos de red en tiempo real, lo que es útil para verificar el desempeño de la red, identificar problemas de conectividad o cuellos de botella, y verificar la correcta operación de la infraestructura de red.
Las herramientas de gestión SNMP pueden proporcionar gráficas, alertas y reportes detallados basados en los datos recopilados de los dispositivos.
Verificación de estado de dispositivos:

SNMP se usa para verificar el estado de los dispositivos, como el estado de las interfaces (si están activas o caídas), la cantidad de tráfico que están manejando y si están funcionando correctamente.
Beneficios de usar SNMP:
Automatización: Permite configurar y gestionar múltiples dispositivos a la vez de manera automatizada.
Monitoreo remoto: Los administradores de red pueden supervisar dispositivos de red sin necesidad de estar físicamente presentes.
Detección temprana de problemas: Gracias a las notificaciones TRAP, los administradores pueden recibir alertas de eventos o fallos de dispositivos en tiempo real.


![Imagen de WhatsApp 2024-11-15 a las 00 24 50_5fba003c](https://github.com/user-attachments/assets/c6c569a8-ab56-41d4-95f0-5515fd696a65)
