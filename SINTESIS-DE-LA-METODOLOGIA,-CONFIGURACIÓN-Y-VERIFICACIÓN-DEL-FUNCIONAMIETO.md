La topología implementada utiliza una estructura de red con VLANs y enrutamiento entre ellas, empleando protocolos de enrutamiento y configuraciones de DHCPv6. Los principales dispositivos incluyen un multilayer switch (MLSW), un router (Router R2_ESP), y un switch de acceso (SW5_Intranet), configurados para administrar el tráfico en distintas VLANs y asegurar la conectividad mediante protocolos de autenticación y VPN para seguridad en las comunicaciones.

## Configuración

### Multilayer Switch :
-Configuración de interfaces para trunking, permitiendo el tráfico de VLANs específicas (10, 20, 30 y 99) y configurando el modo trunk en las interfaces.

-Creación de interfaces VLAN con direcciones IPv6 asignadas para cada VLAN (10, 20, 30 y 99)​

![image](https://github.com/user-attachments/assets/09869bf9-f2c2-4458-a3f3-ff349fe56a33)

### Router :
-Configuración de pools DHCPv6 para cada VLAN, asignando prefijos de direcciones y servidores DNS para proporcionar conectividad IPv6​(R2_ESP_running-config).

![image](https://github.com/user-attachments/assets/71821689-76d2-4e8d-90fa-bb16534dee49)


-Configuración de túnel VPN con políticas de seguridad (AES y autenticación pre-share) y uso de transform-set para asegurar el tráfico entre redes​(R2_ESP_running-config).

![image](https://github.com/user-attachments/assets/0f612d87-2351-4c92-b9d1-2cf647611882)


-Configuración de OSPF para enrutamiento, asegurando la conectividad en redes externas.

![image](https://github.com/user-attachments/assets/9293213b-f600-4c9f-a0c0-747e692cb793)


### Switch de acceso :

-Asignación de VLANs a los puertos de acceso y configuración de puertos de enlace troncal para el tráfico inter-VLAN en las interfaces FastEthernet.

![image](https://github.com/user-attachments/assets/664f4c3c-ed13-49c0-9991-c8db4d4574a8)

-Configuración de Per-VLAN Spanning Tree Plus (PVST+) en modo PVST para evitar loops en la red.

![image](https://github.com/user-attachments/assets/d514e973-b93b-427d-8d37-661ae8afc4b2)

