
# 🧪 TP HSRP + RIP — Semaine 6

## 🎯 Objectifs
- Faire en sorte que **R1 soit prioritaire** en tant que passerelle.
- Configurer l’adresse **virtuelle** de la passerelle sur `201.0.0.1`.
- Si l’interface **G0/1 de R1 tombe**, **R2** doit automatiquement prendre le relais.
- Utiliser le **protocole RIP** pour le routage entre R1, R2 et R3.

---

## 🔧 Configuration de HSRP (Hot Standby Router Protocol)

### 🔹 Sur **R1** (passerelle principale)
```bash
interface GigabitEthernet0/0
 standby 1 ip 201.0.0.1               # IP virtuelle commune (gateway du PC)
 standby 1 priority 110               # R1 est prioritaire avec une valeur plus haute que R2
 standby 1 preempt                    # Reprend le rôle s’il redevient actif après une panne
 standby 1 track GigabitEthernet0/1 20   # Si G0/1 tombe, la priorité diminue de 20 points
```

### 🔹 Sur **R2** (passerelle de secours)
```bash
interface GigabitEthernet0/0
 standby 1 ip 201.0.0.1               # IP virtuelle identique
 standby 1 priority 100               # Priorité plus faible
 standby 1 preempt                    # Peut devenir actif si R1 tombe
```

**Explication** :
- `standby 1` : groupe HSRP numéro 1.
- `ip 201.0.0.1` : IP virtuelle utilisée comme passerelle par les hôtes.
- `priority` : routeur avec la plus haute priorité devient actif.
- `preempt` : permet de reprendre le rôle de routeur actif.
- `track` : si une interface chute, baisse la priorité (failover rapide).

---

## 📡 Configuration RIP (Routing Information Protocol)

### Exemple pour **R1**
```bash
router rip
 version 2
 no auto-summary
 network 200.0.0.0
 network 201.0.0.0
 network 202.0.0.0
```
À adapter sur R2 et R3 en fonction des réseaux connectés.

**Explication** :
- `version 2` : permet d'utiliser le VLSM et le multicast (224.0.0.9).
- `no auto-summary` : désactive le résumé automatique des routes.
- `network` : indique les réseaux sur lesquels RIP sera activé.

---

## 🖥 Configuration de PC1
- **Adresse IP** : `201.0.0.254`
- **Masque de sous-réseau** : `255.255.255.0`
- **Passerelle par défaut** : `201.0.0.1` ✅ (l'adresse virtuelle HSRP)

---

## ✅ Vérifications à effectuer

### 1. Vérification HSRP
```bash
show standby
```
- Vérifier que R1 est l’**actif**.
- R2 doit être en **standby**.

### 2. Test de basculement
- **Désactivez** l’interface G0/1 de R1 avec :
```bash
interface GigabitEthernet0/1
 shutdown
```
- R2 devient actif si le suivi HSRP est bien configuré.

### 3. Vérification du routage
- Ping depuis PC1 vers `1.1.1.1` (loopback de R3).
- `show ip route` pour valider les routes RIP sur tous les routeurs.

---

## 🧠 Concepts clés

### 🔸 HSRP (Hot Standby Router Protocol)
- Permet la **redondance** de la passerelle par défaut.
- Utilise une **adresse IP virtuelle** partagée entre deux routeurs.
- Un **routeur actif** et un **standby** assurent la continuité du service.

### 🔸 RIP (Routing Information Protocol)
- Protocole **de vecteur de distance**.
- Max 15 sauts (limite d’échelle).
- Utilise des **annonces périodiques** pour échanger les routes.

---

✔️ Exercice réussi si :
- PC1 utilise `201.0.0.1` comme passerelle.
- R1 est actif, mais R2 prend le relais en cas de panne.
- Le routage RIP permet à PC1 d’atteindre tous les réseaux.
