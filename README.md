# 03 — VPN IPSec Route-Based VTI — IKEv1 + IKEv2 (combinados)

> **Laboratorio de Redes y VPN** | PNetLab + Cisco IOSv
> 📌 Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026

---

## Índice

1. [Objetivo del laboratorio](#1-objetivo-del-laboratorio)
2. [Objetivo de la VPN](#2-objetivo-de-la-vpn)
3. [Conceptos clave](#3-conceptos-clave)
4. [Parámetros de configuración](#4-parámetros-de-configuración)
5. [Documentación de la red](#5-documentación-de-la-red)
6. [Scripts de configuración](#6-scripts-de-configuración)
7. [Verificación y funcionamiento](#7-verificación-y-funcionamiento)
8. [Capturas de pantalla](#8-capturas-de-pantalla)
9. [Archivos del repositorio](#9-archivos-del-repositorio)

---

## 1. Objetivo del laboratorio

Demostrar la implementación de una VPN Site-to-Site usando **Virtual Tunnel Interface (VTI)** configurando **IKEv1 e IKEv2 simultáneamente** en los mismos routers. No se usa ACL para definir el tráfico — el **enrutamiento via Tunnel0** decide qué paquetes se cifran. El ipsec profile incluye `set ikev2-profile` para soportar ambos protocolos.

---

## 2. Objetivo de la VPN

| Campo | Detalle |
|-------|---------|
| **Tipo** | Site-to-Site Route-Based |
| **Interfaz** | Virtual Tunnel Interface (Tunnel0) |
| **IKE** | IKEv1 + IKEv2 coexistiendo |
| **Tunnel mode** | ipsec ipv4 |
| **Plataforma** | PNetLab — Cisco IOSv |
| **Red del túnel** | 10.0.0.0/30 |

---

## 3. Conceptos clave

### Policy-Based vs Route-Based

| Aspecto | Policy-Based | Route-Based VTI |
|---------|-------------|-----------------|
| Define tráfico cifrado | ACL extendida | Ruta estática/dinámica |
| Crypto map | En interfaz WAN | **No existe** |
| Interfaz túnel | **No existe** | Tunnel0 con IP propia |
| Escalabilidad | Baja | Alta |
| Visibilidad en routing | No | Sí (`show ip route`) |
| Enrutamiento dinámico | No | Sí (OSPF/EIGRP) |

### Estructura del VTI

```
Paquete LAN → entra por Tunnel0
                    ↓
            IPSec cifra automáticamente
                    ↓
            Sale por e0/1 hacia ISP
            [IP WAN] [ESP cifrado]
```

### IKEv1 e IKEv2 coexistiendo

```
R1 tiene configurado:
  ├── crypto isakmp policy 10      ← IKEv1
  └── crypto ikev2 profile         ← IKEv2

El ipsec profile une ambos:
  └── crypto ipsec profile IPSEC_PROFILE
       ├── set transform-set TS_VTI
       └── set ikev2-profile PROFILE_IKEv2

Tunnel0 aplica el profile:
  └── tunnel protection ipsec profile IPSEC_PROFILE
```

---

## 4. Parámetros de configuración

### IKEv1

| Parámetro | Valor |
|-----------|-------|
| Policy | 10 |
| Cifrado | AES-256 |
| Hash | SHA-256 |
| Auth | Pre-share |
| Grupo DH | 14 |
| PSK | `C1sc0VPN123!` |

### IKEv2

| Parámetro | Valor |
|-----------|-------|
| Proposal | `PROP_IKEv2` |
| Cifrado | AES-CBC-256 |
| Integridad | SHA-256 |
| Grupo DH | 14 |
| PSK | `C1sc0VPN123!` |

### Tunnel0 VTI

| Parámetro | R1 | R2 |
|-----------|----|----|
| IP | 10.0.0.1/30 | 10.0.0.2/30 |
| Source | e0/1 | e0/1 |
| Destination | 20.23.10.2 | 20.23.13.1 |
| **Mode** | **ipsec ipv4** | **ipsec ipv4** |
| Protection | IPSEC_PROFILE | IPSEC_PROFILE |
| Ruta | `172.20.10.0/24 Tunnel0` | `172.20.31.0/24 Tunnel0` |

---

## 5. Documentación de la red

### Topología

```
  VPC-A              SITE A                         SITE B            VPC-B
172.20.31.10    ┌─────────────┐                ┌─────────────┐   172.20.10.10
    │           │     R1      │                │     R2      │        │
  [SW-A]───────>│172.20.31.1  │────────────────│172.20.10.1  │<──[SW-B]
                │20.23.13.1   │     ISP        │20.23.10.2   │
                │Tun0:10.0.0.1│                │Tun0:10.0.0.2│
                └─────────────┘                └─────────────┘

         ◄═ Tunnel0 ↔ Tunnel0 (VTI IPSec IKEv1+IKEv2) ═►
                    Red: 10.0.0.0/30
```

### Tabla de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|-------------|----------|-------------|---------|-------------|
| R1 | e0/0 | 172.20.31.1 | /24 | LAN Site A |
| R1 | e0/1 | 20.23.13.1 | /30 | WAN hacia ISP |
| R1 | Tunnel0 | 10.0.0.1 | /30 | VTI IPSec |
| ISP | e0/1 | 20.23.13.2 | /30 | Hacia R1 |
| ISP | e0/0 | 20.23.10.1 | /30 | Hacia R2 |
| R2 | e0/1 | 20.23.10.2 | /30 | WAN hacia ISP |
| R2 | e0/0 | 172.20.10.1 | /24 | LAN Site B |
| R2 | Tunnel0 | 10.0.0.2 | /30 | VTI IPSec |
| VPC-A | eth0 | 172.20.31.10 | /24 | Host Site A |
| VPC-B | eth0 | 172.20.10.10 | /24 | Host Site B |

---

## 6. Scripts de configuración

### 6.1 R1 — VTI IKEv1 + IKEv2

```bash
enable
configure terminal
hostname R1
no ip domain-lookup

interface ethernet0/0
 ip address 172.20.31.1 255.255.255.0
 no shutdown

interface ethernet0/1
 ip address 20.23.13.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.23.13.2

! --- IKEv1 ---
crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400

crypto isakmp key C1sc0VPN123! address 20.23.10.2

! --- IKEv2 ---
crypto ikev2 proposal PROP_IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL_IKEv2
 proposal PROP_IKEv2

crypto ikev2 keyring KEYRING_VPN
 peer R2
  address 20.23.10.2
  pre-shared-key C1sc0VPN123!

crypto ikev2 profile PROFILE_IKEv2
 match identity remote address 20.23.10.2 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYRING_VPN

! --- Fase 2 (sirve para IKEv1 e IKEv2) ---
crypto ipsec transform-set TS_VTI esp-aes 256 esp-sha256-hmac
 mode tunnel

crypto ipsec profile IPSEC_PROFILE
 set transform-set TS_VTI
 set ikev2-profile PROFILE_IKEv2

! --- TUNNEL0 VTI ---
interface tunnel0
 ip address 10.0.0.1 255.255.255.252
 tunnel source ethernet0/1
 tunnel destination 20.23.10.2
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC_PROFILE
 no shutdown

ip route 172.20.10.0 255.255.255.0 tunnel0

end
write memory
```

---

## 7. Verificación y funcionamiento

```bash
# Tunnel0 up/up con modo ipsec ipv4
show interface tunnel0

# IKEv1 SA
show crypto isakmp sa

# IKEv2 SA
show crypto ikev2 sa

# Contadores
show crypto ipsec sa | include encaps|decaps

# Ruta via Tunnel0
show ip route

# Ping desde VPC-A
ping 172.20.10.10
```

### Salida esperada — show interface tunnel0

```
Tunnel0 is up, line protocol is up
  Internet address is 10.0.0.1/30
  Tunnel source 20.23.13.1 (Ethernet0/1), destination 20.23.10.2
  Tunnel protocol/transport IPSEC/IP
  Tunnel protection via IPSec (profile "IPSEC_PROFILE")
```

### Salida esperada — show ip route

```
S    172.20.10.0/24 [1/0] via 0.0.0.0, Tunnel0
```

---

## 8. Capturas de pantalla

### 8.1 Topología en PNetLab
```
[CAPTURA 1] — Todos los nodos activos.
```
### 8.2 show interface tunnel0
```
[CAPTURA 2] — Tunnel0 up/up, modo ipsec ipv4, profile IPSEC_PROFILE.
```
### 8.3 show crypto ikev2 sa
```
[CAPTURA 3] — IKEv2 SA en READY.
```
### 8.4 show ip route — ruta via Tunnel0
```
[CAPTURA 4] — Ruta estática 172.20.10.0/24 via Tunnel0.
```
### 8.5 Ping exitoso
```
[CAPTURA 5] — ping 172.20.10.10 exitoso desde VPC-A.
```

---

## 9. Archivos del repositorio

```
20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2/
├── README.md
├── 20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2_Documentacion.pdf
├── capturas/
│   ├── 01_topologia_pnetlab.png
│   ├── 02_tunnel0_ipsec.png
│   ├── 03_ikev2_sa.png
│   ├── 04_ip_route_tunnel0.png
│   └── 05_ping_exitoso.png
└── scripts/
    ├── 20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2_R1.txt
    ├── 20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2_R2.txt
    └── 20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2_ISP.txt
```

---

> 📹 **Video:** Ver `links.txt`
> 📄 **PDF:** `20231310_IPSec-RouteBased-VTI-IKEv1-IKEv2_Documentacion.pdf`

*Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026*
# IPSec-RouteBased-VTI-IKEv1-IKEv2
