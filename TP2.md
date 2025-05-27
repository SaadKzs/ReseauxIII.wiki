
# 🧠 TP2 – Configuration des interfaces, routage IPv4/IPv6 statique et vérifications

## 🧾 Objectif global
Ce TP en plusieurs exercices permet d'apprendre à configurer :
- les interfaces IPv4 et IPv6 sur routeurs et PC,
- le routage statique (récursif, connecté, spécifié),
- les routes par défaut IPv4/IPv6 (classiques + flottantes),
- les routes vers hôte (`/32`, `/128`),
- à tester la connectivité (`ping`, `tracert`).

---

## 🧩 Exercice 1 : Configuration des interfaces IPv4 et IPv6

### 🔧 R1 (interfaces IPv4)
```bash
interface g0/0
ip address 172.16.20.1 255.255.255.128
no shutdown

interface g0/1
ip address 172.16.20.129 255.255.255.128
no shutdown
```

### 🔧 PC1 / PC2
- IP : 172.16.20.10 / 172.16.20.138
- Gateway : 172.16.20.1 / 172.16.20.129

### 🔧 R2 (IPv6)
```bash
interface g0/0
ipv6 address 2001:DB8:C0DE:12::1/64
ipv6 address fe80::2 link-local
no shutdown

interface g0/1
ipv6 address 2001:DB8:C0DE:13::1/64
no shutdown
```

### 🔧 PC3 / PC4
- IPv6 : 2001:DB8:C0DE:12::A / 13::A
- Gateway : fe80::2

---

## 🧩 Exercice 2 : Routage statique IPv6

### 🔧 Activation du routage
```bash
ipv6 unicast-routing
```

### 🔧 R1 (routes récursives)
```bash
ipv6 route 2001:DB8:1:2::/64 2001:DB8:1:A001::2
```

### 🔧 R2 (connectée et spécifiée)
```bash
ipv6 route 2001:DB8:1:1::/64 s0/0/0
ipv6 route 2001:DB8:1:3::/64 2001:DB8:1:A002::2 s0/0/1
```

### 🔧 R3 (route par défaut)
```bash
ipv6 route ::/0 2001:DB8:1:A002::1
```

---

## 🧩 Exercice 3 : Configuration complète IPv6

### 🔧 R1
```bash
interface g0/0
ipv6 address 2001:db8:1:1::1/64
ipv6 address fe80::1 link-local
no shutdown
```

### 🔧 Clients : gateway `fe80::1`
- Accounting : `2001:db8:1:1::4`
- CAD : `2001:db8:1:2::4`

### 🔧 Test navigateur
- `http://2001:db8:1:1::4` ✅
- `http://2001:db8:1:2::4` ✅

---

## 🧩 Exercice 4 : Routes par défaut Edge_Router

### IPv4
```bash
ip route 0.0.0.0 0.0.0.0 10.10.10.1
ip route 0.0.0.0 0.0.0.0 10.10.10.5 5
```

### IPv6
```bash
ipv6 route ::/0 2001:db8:a:1::1
ipv6 route ::/0 2001:db8:a:2::1 5
```

---

## 🧩 Exercice 5 : Routes internes depuis ISP1

### IPv4 vers LAN1/LAN2
```bash
ip route 192.168.10.16 255.255.255.240 10.10.10.2
ip route 192.168.11.32 255.255.255.224 10.10.10.2

ip route 192.168.10.16 255.255.255.240 198.0.0.2 5
ip route 192.168.11.32 255.255.255.224 198.0.0.2 5
```

### IPv6 vers LAN1/LAN2
```bash
ipv6 route 2001:db8:1:10::/64 2001:db8:a:1::2
ipv6 route 2001:db8:1:11::/64 2001:db8:a:1::2

ipv6 route 2001:db8:1:10::/64 2001:db8:f:f::2 5
ipv6 route 2001:db8:1:11::/64 2001:db8:f:f::2 5
```

---

## 🧩 Exercice 6 : Host Routes (Customer Server)

### IPv4
```bash
ip route 198.0.0.10 255.255.255.255 10.10.10.1
ip route 198.0.0.10 255.255.255.255 10.10.10.5 5
```

### IPv6 (/128 obligatoire)
```bash
ipv6 route 2001:db8:f:f::10/128 2001:db8:a:1::1
ipv6 route 2001:db8:f:f::10/128 2001:db8:a:2::1 5
```

---

## 📚 Commandes clés

| Commande                        | Description                                |
|--------------------------------|--------------------------------------------|
| `ipv6 unicast-routing`         | Active le routage IPv6                     |
| `ip route`, `ipv6 route`       | Ajoute des routes (statique, flottante)   |
| `show ip route` / `ipv6 route` | Vérifie la table de routage               |
| `ping`, `tracert`, `tracert -6`| Test de connectivité et de chemin         |
| `show ipv6 interface brief`    | Affiche les adresses IPv6                 |

---

✅ **TP2 terminé avec succès !**
