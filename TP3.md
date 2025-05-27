
TP Réseaux – Semaine 3 : Routage IPv6 et Services

---

## 🧪 Exercice 1 : OSPFv3 en zone unique

### ✅ Objectif :
Configurer OSPFv3 sur une topologie à trois routeurs et vérifier la connectivité entre les hôtes IPv6.

### ⚙️ Commandes utilisées :

```bash
R1(config)# ipv6 unicast-routing
```
> Active le routage IPv6 sur le routeur (obligatoire pour utiliser OSPFv3).

```bash
R1(config)# ipv6 router ospf 10
R1(config-rtr)# router-id 1.1.1.1
```
> Crée le processus OSPFv3 avec un ID de processus 10 et attribue un router-id unique au routeur.

```bash
R1(config-if)# ipv6 ospf 10 area 0
```
> Active OSPFv3 sur une interface pour la zone 0.

```bash
R1# show ipv6 ospf neighbor
```
> Affiche les voisins OSPFv3 détectés.

```bash
R1# show ipv6 route ospf
```
> Vérifie les routes OSPFv3 apprises dynamiquement.

---

## 🧪 Exercice 2 : Routage statique + résolution DNS

### ✅ Objectif :
Analyser les messages de découverte de voisin (ND) et tester la résolution DNS.

### ⚙️ Commandes utilisées :

```bash
R1# debug ipv6 nd
```
> Affiche les messages de découverte de voisin pour le diagnostic (comme les annonces de routeur ou les requêtes NS/NA).

```bash
R1# clear ipv6 neighbors
```
> Supprime la table de voisins ND pour forcer une redécouverte (utile pour le dépannage).

### 📌 Conclusion :
On observe comment les hôtes obtiennent l'adresse du routeur par les annonces ND, et comment le DNS fonctionne pour résoudre un nom de domaine en IPv6.

---

## 🧪 Exercice 3 : DHCPv6 Stateless et Stateful

### ✅ Objectif :
Configurer différentes formes de DHCPv6 : SLAAC, Stateless et Stateful DHCPv6.

### ⚙️ Points de configuration :

- **SLAAC** : Configuration automatique de l’adresse IPv6 basée sur le préfixe reçu via RA (Router Advertisement).
- **Stateless DHCPv6** : Le routeur annonce le préfixe mais les infos DNS sont données par un serveur DHCPv6.
- **Stateful DHCPv6** : Toutes les infos (adresse IPv6 + DNS) sont données par le serveur DHCPv6.

### ⚙️ Commandes serveur générique (stateful) :

- Configurer l’interface :
```bash
Server config > Services > DHCPv6
```
- Choisir le pool, le DNS, et les paramètres de distribution (RA ou full DHCPv6).

### Commandes clients :
Sur les PC :
- Menu `Desktop > IP Configuration` :
  - Choisir `IPv6 Configuration > Automatic` ou `DHCP`.

---

## 🧪 Exercice 4 : Routage RIPng

### ✅ Objectif :
Remplacer les routes statiques par du routage dynamique RIPng.

### ⚙️ Commandes utilisées :

```bash
R1(config)# ipv6 router rip FORMATION
```
> Crée le processus RIPng nommé `FORMATION`.

```bash
R1(config-if)# ipv6 rip FORMATION enable
```
> Active RIPng sur l’interface actuelle.

```bash
R1# show ipv6 rip
```
> Affiche les routes IPv6 apprises via RIPng.

---

## 📎 Résumé des commandes clés

| Commande | Rôle |
|---------|------|
| `ipv6 unicast-routing` | Active le routage IPv6 |
| `ipv6 router ospf <id>` | Démarre OSPFv3 |
| `router-id <ip>` | Définit l'identifiant OSPF |
| `ipv6 ospf <id> area <id>` | Lie l’interface à OSPFv3 |
| `ipv6 rip <name> enable` | Active RIPng |
| `debug ipv6 nd` | Analyse des messages de découverte |
| `show ipv6 ospf neighbor` | Vérifie les voisins OSPF |
| `show ipv6 route` | Affiche les routes IPv6 |

---

## 📌 Bilan semaine 3

- ✅ Mise en place d’un routage dynamique (OSPFv3, RIPng)
- ✅ Analyse des messages ND
- ✅ Configuration de DHCPv6 (stateless, stateful)
- ✅ Résolution DNS en IPv6

