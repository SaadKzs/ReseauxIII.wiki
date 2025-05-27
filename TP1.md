
# 🧾 Rapport Wiki – TP : EIGRP IPv4 & IPv6 (Configuration, dépannage, propagation de route par défaut)

## 🗂️ Sommaire
1. Introduction générale  
2. Exercice 1 – Prédiction du chemin (RIP vs EIGRP)  
3. Exercice 2 – Configuration de base d’EIGRP en IPv4  
4. Exercice 3 – Dépannage du protocole EIGRP en IPv4  
5. Exercice 4 – Configuration de base d’EIGRP en IPv6  
6. Exercice 5 – Propagation d’une route par défaut en EIGRP (IPv4 & IPv6)  
7. Conclusion  

---

## 1. 🧠 Introduction
Ce TP a pour but de maîtriser le protocole de routage dynamique **EIGRP**, en explorant ses fonctionnalités en **IPv4 et IPv6**. Il couvre la configuration, la comparaison avec RIP, la détection et correction de problèmes de voisinage, et la propagation des routes par défaut.

---

## 2. 🔁 Exercice 1 – Prédiction du chemin (RIP vs EIGRP)

### Objectif
Comparer le comportement de RIP et EIGRP dans le choix de la meilleure route.

| Protocole | Critère utilisé     | Comportement     | Avantage              |
|-----------|----------------------|-------------------|------------------------|
| RIP       | Nombre de sauts      | Route la plus courte (hop count) | Simplicité |
| EIGRP     | Bande passante + délai | Route la plus performante      | Performance réseau |

---

## 3. ⚙️ Exercice 2 – Configuration de base d’EIGRP en IPv4

### Commandes utilisées

```bash
router eigrp 1
network 172.16.0.0 0.0.255.255
no auto-summary
passive-interface g0/0
```

### Explication

- `router eigrp 1` : Démarre EIGRP avec l'AS 1.
- `network` : Spécifie quels réseaux participeront à EIGRP.
- `no auto-summary` : Désactive la récapitulation automatique des routes de classe.
- `passive-interface` : Empêche l'envoi de mises à jour sur une interface (LAN typiquement).

---

## 4. 🛠️ Exercice 3 – Dépannage du protocole EIGRP en IPv4

### Problèmes rencontrés et solutions

| Problème                      | Solution                                 |
|------------------------------|------------------------------------------|
| Mauvais numéro d'AS          | Corrigé avec `router eigrp 11`           |
| Voisinage inexistant         | Vérifié avec `show ip eigrp neighbors`   |
| Interfaces inactives         | Résolu avec `no shutdown` sur interfaces |
| Mauvais `network` configuré  | Corrigé avec le bon `wildcard mask`      |

---

## 5. 🌐 Exercice 4 – Configuration de base d’EIGRP en IPv6

### Commandes utilisées

```bash
ipv6 unicast-routing
ipv6 router eigrp 1
eigrp router-id 1.1.1.1
no shutdown

interface g0/0
ipv6 eigrp 1
```

### Explication

- `ipv6 unicast-routing` : Active le routage IPv6 globalement.
- `ipv6 router eigrp 1` : Lance EIGRP pour IPv6 avec l'AS 1.
- `eigrp router-id` : Obligatoire pour IPv6.
- `ipv6 eigrp 1` : Active EIGRP sur une interface.

---

## 6. 🌍 Exercice 5 – Propagation d’une route par défaut

### 📘 En IPv4

#### Sur IPv4-Edge

```bash
ip route 0.0.0.0 0.0.0.0 209.165.200.225
router eigrp 1
redistribute static
```

**Explication :**  
- Crée une route par défaut.
- `redistribute static` permet à EIGRP de la propager.

### 📗 En IPv6

#### Sur IPv6-Edge

```bash
ipv6 route ::/0 2001:DB8:CAFE:ABCD::1

ipv6 router eigrp 1
eigrp router-id 6.6.6.6
no shutdown
redistribute static
```

**Explication :**  
- Crée et propage une route IPv6 par défaut dans EIGRP.

---

## 🧪 Tests de connectivité

```bash
ping 64.100.1.10         # Depuis PC1/PC2 (IPv4)
ping 2001:DB8:CAFE:1::3  # Depuis PC3/PC4 (IPv6)
```

---

## 🏁 Conclusion

Ce TP nous a permis de :  
- Maîtriser la configuration de **EIGRP IPv4 et IPv6**  
- Comparer **RIP vs EIGRP**  
- Corriger des erreurs de voisinage EIGRP  
- **Propager dynamiquement** des routes par défaut vers l’Internet  
- Vérifier la **connectivité complète** entre réseaux internes et externes
