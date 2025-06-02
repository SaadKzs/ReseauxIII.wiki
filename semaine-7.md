
# Semaine 7 – Exercice 1 : Configuration d’un Réseau Sans Fil dans Packet Tracer

## 🎯 Objectifs
- Se connecter à un routeur sans fil (WR)
- Configurer le routeur sans fil (SSID, sécurité)
- Connecter des périphériques filaires et sans fil
- Ajouter un point d'accès (AP) pour étendre la couverture Wi-Fi
- Mettre à jour les paramètres réseau (mot de passe, DHCP)

---

## Partie 1 : Connexion au Routeur Sans Fil

### 🔌 Étape 1 : Connexion de l’administrateur au WR via câble Ethernet 
- Câble utilisé : **Copper Straight-Through**
- Ports : `Admin > FastEthernet0` vers `WR > Ethernet`

Résultat attendu : **Triangles verts** (connexion établie)

### 🧭 Étape 2 : Configuration DHCP sur l’ordinateur Admin
- Aller dans `Admin > Bureau > Configuration IP`
- Sélectionner **DHCP** pour recevoir automatiquement une IP

📝 **Vérifications** :
- IP : ex. 192.168.0.100
- Masque : 255.255.255.0
- Passerelle : 192.168.0.1 (celle de WR)

### 🌐 Étape 3 : Accès Web à WR
- Dans `Admin > Bureau > Navigateur Web`
- URL : `192.168.0.1`
- Identifiants : `admin / admin`

---

## Partie 2 : Configuration des Paramètres Sans Fil

### 📡 Étape 1 : SSID et Fréquence
- `Sans fil > Paramètres sans fil de base`
  - SSID (2,4 GHz) : **aCompany**
  - Canal : **6 - 2,437 GHz**
  - Désactiver les fréquences 5 GHz

### 🔐 Étape 2 : Sécurité Wi-Fi
- `Sans fil > Sécurité sans fil`
  - Mode : **WPA2 Personnel**
  - Cryptage : **AES**
  - Clé : `Cisco123!`

### 📲 Étape 3 : Connexion des clients sans fil
- Ordinateurs portables : `Bureau > PC sans fil`
  - Sélectionner le réseau **aCompany**
  - Entrer `Cisco123!`
  - Se connecter → test de ping ou site `www.cisco.pka`

---

## Partie 3 : Extension de Couverture avec AP

### 🛜 Étape 1 : Configuration du Point d’Accès
- Connexion via câble Ethernet de `AP port 0` à `WR`
- `AP > Config > Port 1`
  - SSID : **aCompany**
  - Sécurité : **WPA2-PSK**
  - Clé : `Cisco123!`
  - Cryptage : **AES**

### 📶 Étape 2 : Connexion d’un PC au point d’accès
- Choisir le **signal le plus fort**
- Se connecter avec les bons identifiants

---

## Partie 4 : Tâches Administratives

### 🔐 Étape 1 : Changement de mot de passe WR
- `Administration > Gestion`
  - Nouveau mot de passe : `cisco`

### 📊 Étape 2 : Changement de Plage DHCP
- Nouvelle adresse LAN : `192.168.50.1`
- Nouvelle plage DHCP : `192.168.50.100–149`
- DNS : `209.165.201.1`

**Renouvellement IP** :
```bash
ipconfig /renew
```

📌 Après modification, l’accès WR expirera. Relancer le navigateur avec la nouvelle IP (`192.168.50.1`) et vérifier l’accès Internet.

---

## ✅ Résumé des Commandes/Concepts

| Élément | Détail |
|--------|--------|
| DHCP | Attribution automatique d’adresse IP |
| WPA2 AES | Sécurité Wi-Fi avancée |
| SSID | Nom du réseau Wi-Fi |
| ipconfig /renew | Renouvelle la configuration DHCP d’un client |
| Interface Web | Administration du routeur via navigateur |

---

## 🧠 Bilan

- Le WR agit comme routeur et commutateur local
- Le DHCP gère les IP des clients connectés
- Le Wi-Fi est sécurisé et extensible via un AP
- L’administration se fait via l’interface Web de WR
