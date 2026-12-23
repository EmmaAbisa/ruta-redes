\# 00 - Diagnóstico



\## Objetivo

Red con VLAN 10 (oficina), 20 (cámaras) y 30 (invitados), ruteo entre VLANs y DHCP. Invitados no debe llegar a cámaras.



\## Estado

Terminado. 22 de diciembre de 2026.



\## Topología

!\[Topología](capturas/topologia.png)



\## Direccionamiento

| VLAN | Red | Gateway |

| --- | --- | --- |

| 10 Oficina | 192.168.10.0/24 | 192.168.10.1 |

| 20 Cámaras | 192.168.20.0/24 | 192.168.20.1 |

| 30 Invitados | 192.168.30.0/24 | 192.168.30.1 |



\## Qué configuré

\- VLANs, puertos access y trunks 802.1Q.

\- Ruteo entre VLANs con SVIs en el switch 3560.

\- DHCP en el 3560.

\- ACL para bloquear invitados hacia cámaras.



\## Pruebas

!\[Trunks](capturas/trunks.png)

!\[Rutas](capturas/rutas.png)

!\[Ping desde invitado](capturas/ping-invitado.png)



\## Qué me costó (a repasar)

\- Comandos de access y trunk.

\- Ruteo entre VLANs, DHCP y ACL: los hice con guía.



\## Pendiente

\- Configurar el enlace con el router.

