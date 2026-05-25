# Simulación de Red Empresarial — Cisco Packet Tracer

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-VLANs%20%7C%20OSPF%20%7C%20NAT%20%7C%20DHCP-blue)
![Status](https://img.shields.io/badge/Status-Completado-success)

> Simulación completa de una red empresarial con dos departamentos, enrutamiento dinámico,
> seguridad por ACLs, administración remota SSH y salida a internet mediante NAT.

---

## Descripción

Este proyecto simula la infraestructura de red de una empresa con dos departamentos
separados por VLANs, comunicados mediante OSPF, con servidor web interno, seguridad
por listas de control de acceso y salida a internet por NAT.

---

## Topología de Red

<img src="Images/topologia.png" alt="topologia" width="500">

## Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| **VLANs** | Segmentación de red por departamentos |
| **OSPF** | Enrutamiento dinámico entre routers |
| **DHCP** | Asignación automática de IPs |
| **NAT/PAT** | Traducción de IPs privadas a pública |
| **ACL** | Control de acceso entre departamentos |
| **SSH v2** | Administración remota segura |
| **HTTP Server** | Servidor web interno de la empresa |
| **Cisco IOS** | Configuración por línea de comandos |

---

## Plan de direccionamiento IP

### Redes

| Red | Descripción | Rango de IPs |
|---|---|---|
| 192.168.10.0/24 | VLAN 10 — Administración | .11 - .254 |
| 192.168.20.0/24 | VLAN 20 — Ventas | .11 - .254 |
| 10.0.0.0/30 | Enlace WAN Router0–Router1 | .1 - .2 |
| 200.0.0.0/30 | Enlace WAN Router0–ISP | .1 - .2 |

### Dispositivos

| Dispositivo | Interfaz | IP | Descripción |
|---|---|---|---|
| Router0 | Gi0/0 | 192.168.10.1 | Gateway VLAN 10 |
| Router0 | Gi0/1 | 10.0.0.1 | Enlace a Router1 |
| Router0 | Gi0/2 | 200.0.0.1 | Enlace a ISP |
| Router1 | Gi0/0 | 192.168.20.1 | Gateway VLAN 20 |
| Router1 | Gi0/1 | 10.0.0.2 | Enlace a Router0 |
| RouterISP | Gi0/0 | 200.0.0.2 | ISP |
| RouterISP | Loopback0 | 8.8.8.8 | Simula internet |
| Server0 | FastEthernet | 192.168.10.100 | Servidor HTTP |

---

## Seguridad — ACL

La ACL 100 aplicada en Router1 (interfaz Gi0/0 inbound) implementa la política:

```
✅ Administración (VLAN10) → puede acceder a Ventas (VLAN20)
❌ Ventas (VLAN20) → NO puede acceder a Administración (VLAN10)
✅ Ventas (VLAN20) → puede acceder a internet
```

```ios
access-list 100 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 established
access-list 100 permit icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any
```

---

## SSH — Administración remota

Ambos routers tienen SSH v2 configurado con:
- Usuario: `admin`
- Dominio: `empresa.local`
- Clave RSA: 1024 bits

Para conectarse desde PC0:
```
ssh -l admin 192.168.10.1
```

---

## NAT — Salida a Internet

Router0 implementa NAT con overload (PAT) para traducir todas las IPs privadas
a la IP pública `200.0.0.1`:

```ios
ip nat inside source list 1 interface GigabitEthernet0/2 overload
```

Verificación:
```
Router0# show ip nat translations
Pro  Inside global    Inside local       Outside
icmp 200.0.0.1:5     192.168.10.11:5    8.8.8.8:5
```

---

## Verificaciones

### Ping entre VLANs
```
PC0> ping 192.168.20.11
Reply from 192.168.20.11: bytes=32 time<1ms TTL=126
```

### Ping a internet
```
PC0> ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time<1ms TTL=254
```

### Tabla de ruteo OSPF
```
Router1# show ip route
O    192.168.10.0/24 [110/2] via 10.0.0.1
```

### VLANs en Switch0
```
Switch# show vlan brief
10   Administracion  active  Fa0/1, Fa0/2, Fa0/3, Fa0/4
20   Ventas          active
```

---

## Archivos del proyecto

```
 simulacion-red-empresarial/
   ├── red_empresarial.pkt     ← Archivo Packet Tracer (requiere PT instalado)
   ├── README.md               ← Este archivo
   └── capturas/
       ├── topologia.png       ← Topología completa
       ├── ospf_routes.png     ← Tabla de rutas OSPF
       ├── nat_translations.png← Traducciones NAT
       ├── vlan_brief.png      ← VLANs configuradas
       ├── ping_internet.png   ← Ping a 8.8.8.8
       └── ssh_access.png      ← Sesión SSH desde PC0
```

---

## Cómo abrir el proyecto

1. Instalar [Cisco Packet Tracer](https://www.netacad.com) (requiere cuenta gratuita de Netacad)
2. Clonar este repositorio:
```bash
git clone https://github.com/Knin90/simulacion-red-empresarial.git
cd simulacion-red-empresarial
```
3. Abrir el archivo `red_empresarial.pkt` con Packet Tracer
4. Explorar la topología y verificar las configuraciones

---





