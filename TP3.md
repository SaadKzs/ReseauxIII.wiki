3 – TP Réseaux IPv6

## Exercice 1 : Configuration du routage OSPFv3 de base

### Objectifs :
- Activer le routage IPv6 avec `ipv6 unicast-routing`
- Attribuer un Router-ID (`router-id x.x.x.x`)
- Activer OSPFv3 avec un process ID `10`
- Associer chaque interface à OSPFv3 avec `ipv6 ospf 10 area 0`

### Commandes utilisées :
```bash
R1(config)# ipv6 unicast-routing
R1(config)# ipv6 router ospf 10
R1(config-rtr)# router-id 1.1.1.1
R1(config)# interface g0/0
R1(config-if)# ipv6 ospf 10 area 0
```

### Vérification :
- `show ipv6 ospf neighbor`
- `show ipv6 route ospf`
- `ping` entre PC1, PC2, PC3

---

## Exercice 2 : Analyse des paquets ND + configuration RIPng

### Objectifs :
- Utiliser `debug ipv6 nd` et `clear ipv6 neighbors` pour observer les Neighbor Discovery
- Tester la résolution DNS avec `ping formation.lab`
- Remplacer les routes statiques par RIPng

### Commandes RIPng :
```bash
R1(config)# ipv6 router rip formation
R1(config)# interface g0/1
R1(config-if)# ipv6 rip formation enable
```

---

## Exercice 3 : SLAAC

### Ce que tu devais apprendre :
- SLAAC (Stateless Address Autoconfiguration) permet aux hôtes IPv6 de s’auto-configurer sans serveur DHCP.
- L'adresse se construit à partir du préfixe envoyé par le routeur (RA).

---

## Exercice 4 : DHCPv6 – Modes Stateless et Stateful

### Objectifs :
Configurer le réseau dans les 5 modes :
1. SLAAC (Stateless autoconfiguration)
2. Stateless DHCPv6 (le routeur fournit l’adresse + client demande DNS à un serveur)
3. Stateful DHCPv6 (le serveur fournit adresse + DNS)
4. Stateless DHCPv6 avec serveur générique
5. Stateful DHCPv6 avec serveur générique

### Exemple de configuration serveur :
- Configurer pool DHCP :
```text
DNS: 2001:db8:cafe::1
Prefix: 2001:db8:1:10::/64
```

- Configurer l'interface client en automatique (et décocher IPv4 si nécessaire)

---

## Résumé des modes d’adressage IPv6 :

| Mode             | Adresse IP       | Gateway         | DNS             |
|------------------|------------------|------------------|------------------|
| SLAAC            | RA (EUI-64)      | Link-local RA   | ✘                |
| Stateless DHCPv6 | RA               | Link-local RA   | DHCPv6           |
| Stateful DHCPv6  | DHCPv6           | DHCPv6 ou manuel| DHCPv6           |

---

## Commandes utiles :

```bash
show ipv6 interface brief
show ipv6 route
debug ipv6 nd
show ipv6 ospf neighbor
```

---

## Notes :
- Le message `OSPFv3-4-AREA_MISMATCH` apparaît si deux routeurs ont des area différentes sur une même liaison.
- Ne pas oublier de faire `no shutdown` sur les interfaces.
- Pour désactiver les logs dans la console : `no logging console`
