
# 📘 Semaine 5 – TP Réseaux IPv6 : Tunnel 6to4 manuel & ISATAP

## 🔧 Objectif Général
Apprendre à configurer deux types de tunnels IPv6 sur une infrastructure IPv4 :
- Tunnel manuel 6to4 (point-à-point)
- Tunnel ISATAP (pour connectivité automatique en entreprise)

---

## 🌐 1. Tunnel IPv6 6to4 Manuel

### 🔍 Contexte
On connecte deux réseaux IPv6 à travers un réseau IPv4 intermédiaire. Le tunnel transporte des paquets IPv6 encapsulés dans IPv4.

### ⚙️ Étapes de configuration

#### a) Création de l’interface tunnel :
```bash
interface Tunnel0
```
On entre dans l’interface virtuelle `Tunnel0` qui sera utilisée comme lien point à point.

#### b) Adresse IPv6 du tunnel :
```bash
ipv6 address 2001:DB8:1000::1/64
```
Attribue une adresse IPv6 sur le tunnel.

#### c) Adresse source IPv4 (interface) :
```bash
tunnel source GigabitEthernet0/1
```
**Important** : ne pas utiliser l’adresse IP mais **le nom de l’interface**.

#### d) Adresse destination IPv4 :
```bash
tunnel destination 192.168.12.2
```

#### e) Mode de tunnel :
```bash
tunnel mode ipv6ip
```
Indique que le tunnel transporte de l’IPv6 encapsulé dans de l’IPv4 (pas de IPsec).

#### f) Activation :
```bash
no shutdown
```

### ✅ Vérifications
```bash
show ipv6 interface brief
show ipv6 route
ping <adresse IPv6 distante>
```

---

## 🌐 2. Tunnel ISATAP

### 🔍 Contexte
ISATAP permet à des hôtes IPv6 de communiquer via une infrastructure IPv4 sans configuration manuelle de chaque client.

### ⚙️ Étapes de configuration sur le routeur

#### a) Interface Tunnel0 :
```bash
interface Tunnel0
ipv6 address 2001:DB8:1::254/64
tunnel source GigabitEthernet0/0
tunnel mode ipv6ip isatap
no shutdown
```

### 🔎 Pourquoi ISATAP ?
- Automatise l’attribution d’adresse IPv6 basée sur IPv4.
- Combine IPv6 et IPv4 : utile dans les entreprises qui migrent.

#### Exemple d’adresse ISATAP générée :
```
2001:db8:1::5EFE:192.168.1.1
```
👉 `5EFE` indique ISATAP, suivi de l’adresse IPv4 encodée.

### ✅ Vérifications :
```bash
show ipv6 interface brief
show ipv6 route
ping <IP serveur IPv6>
```

---

## 🧠 Concepts Clés

| Concept             | Description |
|---------------------|-------------|
| **Tunnel IPv6**     | Connexion logique encapsulant IPv6 dans IPv4 |
| **ISATAP**          | Tunnel automatique pour clients internes |
| **Encapsulation**   | Paquet IPv6 transporté dans IPv4 |
| **Tunnel0**         | Interface virtuelle utilisée pour l’encapsulation |
| **tunnel mode**     | Définit le type de tunnel (ipv6ip, isatap…) |
| **tunnel source**   | Interface physique d’entrée du tunnel |
| **show ipv6...**    | Commandes de diagnostic et vérification |

---

## 🧪 Résultats Attendus
- Les pings IPv6 réussissent entre les deux extrémités.
- Les clients reçoivent automatiquement une adresse IPv6 avec ISATAP.
- Le tunnel est actif et visible dans la table de routage.

---
