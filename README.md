# TP B : Siège + 2 agences + datacenter

Réseau d'entreprise multi-sites avec redondance, réalisé sur Cisco Packet Tracer.
**22 équipements** : 4 routeurs, 8 switchs, 8 PC et 2 serveurs.

## 🗺️ Topologie

<img width="1863" height="843" alt="Capture d&#39;écran 2026-12-15 001920" src="https://github.com/user-attachments/assets/6f0c9fce-b0ab-4923-9136-a0fecd81ebeb" />

## 🎯 Objectif

Relier un siège, deux agences et un datacenter, avec un réseau qui reste disponible en cas de panne d'un lien ou d'un routeur.

## 📚 Notions mises en œuvre

| Domaine | Notions |
|---|---|
| Commutation | VLAN, trunk 802.1Q, VLAN natif 99, EtherChannel LACP, Rapid-PVST+ (root primary/secondary), PortFast, BPDU Guard, port-security |
| Routage | Router-on-a-stick, OSPFv2 zone unique (area 0) sur topologie en anneau, router-id, passive-interface |
| Services | DHCPv4 réparti sur 2 routeurs, SSH v2 |
| Bonus (hors programme CCNA 200-301) | PAgP, HSRP |

## 🧩 Plan d'adressage

| Site | VLAN | Réseau | Passerelle |
|---|---|---|---|
| Siège | 10 | 192.168.10.0/24 | VIP HSRP .1 |
| Siège | 20 | 192.168.20.0/24 | VIP HSRP .1 |
| Datacenter | 30 | 192.168.30.0/24 | VIP HSRP .1 |
| Siège | 99 (gestion) | 192.168.99.0/24 | VIP HSRP .1 |
| Agence A | 41 | 192.168.41.0/24 | R3 .1 |
| Agence A | 42 | 192.168.42.0/24 | R3 .1 |
| Agence A | 99 (gestion) | 192.168.43.0/24 | R3 .1 |
| Agence B | 51 | 192.168.51.0/24 | R4 .1 |
| Agence B | 52 | 192.168.52.0/24 | R4 .1 |
| Agence B | 99 (gestion) | 192.168.53.0/24 | R4 .1 |

**Liens entre routeurs**

| Lien | Réseau |
|---|---|
| R1 – R2 | 10.0.12.0/30 |
| R1 – R3 | 10.0.13.0/30 |
| R2 – R4 | 10.0.24.0/30 |
| R3 – R4 | 10.0.34.0/30 |

## 🔧 Rôle de chaque équipement

| Équipement | Rôle |
|---|---|
| R1 | Siège : HSRP actif VLAN 10, 30, 99 (priorité 110), DHCP .11 à .130, OSPF router-id 1.1.1.1 |
| R2 | Siège : HSRP actif VLAN 20 (priorité 110), DHCP .131 à .254, OSPF router-id 2.2.2.2 |
| R3 | Agence A : router-on-a-stick VLAN 41, 42, 99, DHCP, OSPF router-id 3.3.3.3 |
| R4 | Agence B : router-on-a-stick VLAN 51, 52, 99, DHCP, OSPF router-id 4.4.4.4 |
| SW1 | Distribution, root STP VLAN 10, 30, 99, Po1 (LACP) vers SW2 |
| SW2 | Distribution, root STP VLAN 20, Po1 (LACP) vers SW1 |
| SW3, SW4 | Accès siège, uplinks Fa0/21 (SW1) et Fa0/22 (SW2) |
| SW5 | Accès agence A (PC6 VLAN 41, PC7 VLAN 42) |
| SW6 | Accès agence B (PC8 VLAN 51, PC9 VLAN 52) |
| SW7, SW8 | Datacenter, Po2 (PAgP) entre les deux |

## 🖥️ Postes

| Poste | Site | VLAN | Adressage |
|---|---|---|---|
| PC4 (SW3, Fa0/1) | Siège | 10 | DHCP |
| PC5 (SW3, Fa0/2) | Siège | 20 | DHCP |
| PC2 (SW4, Fa0/1) | Siège | 10 | DHCP |
| PC3 (SW4, Fa0/2) | Siège | 20 | DHCP |
| PC6 (SW5, Fa0/1) | Agence A | 41 | DHCP |
| PC7 (SW5, Fa0/2) | Agence A | 42 | DHCP |
| PC8 (SW6, Fa0/1) | Agence B | 51 | DHCP |
| PC9 (SW6, Fa0/2) | Agence B | 52 | DHCP |
| PC0 (Server-Web) | Datacenter | 30 | 192.168.30.10 /24 |
| PC1 (Server-Fichiers) | Datacenter | 30 | 192.168.30.11 /24 |

## ✅ Tests réalisés

| Test | Résultat attendu |
|---|---|
| `ping` PC4 vers PC2 (même VLAN, switchs différents) | Réussi |
| `ping` PC4 vers PC5 (VLAN 10 vers VLAN 20) | Réussi |
| `ping` PC4 vers PC8 (siège vers agence B, via OSPF) | Réussi |
| `ping` PC6 vers Server-Web | Réussi |
| `show standby brief` sur R1 et R2 | R1 actif VLAN 10, 30, 99, R2 actif VLAN 20 |
| `show etherchannel summary` sur SW1 et SW7 | Po1 (LACP) et Po2 (PAgP) en `SU` |
| `show spanning-tree` | SW1 root VLAN 10, 30, 99, SW2 root VLAN 20 |
| `show ip ospf neighbor` | Voisins FULL entre les 4 routeurs |
| Coupure du lien R3 – R4 puis `ping` | Le trafic passe par l'autre côté de l'anneau |
| Extinction de R1 puis `ping` vers la passerelle | R2 prend le relais (HSRP) |

## 📁 Fichiers

- `images/` : la topologie
- `configs/` : la configuration complète de chaque équipement

## 👤 Auteur

**LANDJIDE Urbain Sèdami**, étudiant en Réseau Informatique et cybersécurité à Pigier Bénin.
Préparation au CCNA 200-301.
GitHub : [blacksyn24](https://github.com/blacksyn24)
