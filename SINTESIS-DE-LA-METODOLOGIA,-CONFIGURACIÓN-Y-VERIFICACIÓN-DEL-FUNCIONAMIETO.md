La topología implementada utiliza una estructura de red con VLANs y enrutamiento entre ellas, empleando protocolos de enrutamiento y configuraciones de DHCPv6. Los principales dispositivos incluyen un multilayer switch (MLSW), un router (Router R2_ESP), y un switch de acceso (SW5_Intranet), configurados para administrar el tráfico en distintas VLANs y asegurar la conectividad mediante protocolos de autenticación y VPN para seguridad en las comunicaciones.

## Configuración

### Multilayer Switch (MLSW):
-Configuración de interfaces para trunking, permitiendo el tráfico de VLANs específicas (10, 20, 30 y 99) y configurando el modo trunk en las interfaces.
-Creación de interfaces VLAN con direcciones IPv6 asignadas para cada VLAN (10, 20, 30 y 99)​

### Router (R2_ESP):
-Configuración de pools DHCPv6 para cada VLAN, asignando prefijos de direcciones y servidores DNS para proporcionar conectividad IPv6​(R2_ESP_running-config).
-Configuración de túnel VPN con políticas de seguridad (AES y autenticación pre-share) y uso de transform-set para asegurar el tráfico entre redes​(R2_ESP_running-config).
-Configuración de OSPF para enrutamiento, asegurando la conectividad en redes externas.

### Switch de acceso (SW5_Intranet):
-Asignación de VLANs a los puertos de acceso y configuración de puertos de enlace troncal para el tráfico inter-VLAN en las interfaces FastEthernet, estableciendo VLAN nativa como la 99​(SW5_Intranet_running-co…).
-Configuración de Per-VLAN Spanning Tree Plus (PVST+) en modo PVST para evitar loops en la red.