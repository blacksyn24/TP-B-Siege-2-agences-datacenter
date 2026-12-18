# 🏢 TP B — Siège + 2 agences + datacenter

![Cisco](https://img.shields.io/badge/Cisco-CCNA%20200--301-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Niveau-Interm%C3%A9diaire-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-VLAN%20%2F%20OSPF%20%2F%20HSRP%20%2F%20EtherChannel-purple?style=for-the-badge)

> Un réseau multi-sites qui reste disponible en cas de panne : VLAN, EtherChannel, STP,
> inter-VLAN, DHCP réparti, HSRP, OSPF en anneau, port-security et SSH.

---

## 📋 Description

TP de grande taille réalisé sous Cisco Packet Tracer pour préparer le **CCNA 200-301**.
Il simule le réseau d'une entreprise avec un **siège**, deux **agences** et un **datacenter**.
Les quatre routeurs forment un **anneau OSPF** : si un lien tombe, le trafic passe par l'autre côté.

Le TP combine **10 notions** dans un seul réseau de **22 équipements** :
VLAN et trunks 802.1Q, EtherChannel (LACP et PAgP), Rapid-PVST+, router-on-a-stick,
DHCPv4 réparti sur deux routeurs, HSRP, OSPFv2 zone unique sur topologie en anneau,
PortFast et BPDU Guard, port-security et SSH v2.

> ℹ️ **PAgP** (propriétaire Cisco) et la **configuration de HSRP** sont des bonus :
> ils ne font pas partie du programme CCNA 200-301.

---

## 🗺️ Topologie

<p align="center">
  <img width="1863" height="843" alt="Capture d&#39;écran 2026-12-15 001920" src="https://github.com/user-attachments/assets/380ab08e-b1fa-4223-a823-de8626b3f4ad" />
</p>

<p align="center"><em>Schéma de la topologie du TP B (Siège + Agence A + Agence B + Datacenter)</em></p>

### 🧩 Zones du réseau

| Zone | Équipements | Rôle |
|---|---|---|
| 🏢 Siège (routage) | R1, R2 | Router-on-a-stick, HSRP, DHCP réparti, OSPF |
| 🔁 Siège (commutation) | SW1, SW2, SW3, SW4 | Distribution (SW1, SW2) et accès (SW3, SW4), VLAN 10, 20, 30, 99 |
| 🗄️ Datacenter | SW7, SW8, Server-Web, Server-Fichiers | Serveurs en VLAN 30, Po2 en PAgP |
| 🏬 Agence A | R3, SW5 | Router-on-a-stick, DHCP, VLAN 41, 42, 99 |
| 🏬 Agence B | R4, SW6 | Router-on-a-stick, DHCP, VLAN 51, 52, 99 |

### 🔌 Plan de câblage

| De | Port | Vers | Port | Type de lien | Réseau |
|---|---|---|---|---|---|
| R1 | Gi0/0 | SW1 | Gi0/1 | Trunk 802.1Q | VLAN 10, 20, 30, 99 |
| R2 | Gi0/0 | SW2 | Gi0/1 | Trunk 802.1Q | VLAN 10, 20, 30, 99 |
| R1 | Gi0/1 | R2 | Gi0/1 | Routé (OSPF) | 10.0.12.0/30 |
| R1 | Gi0/2 | R3 | Gi0/1 | Routé (OSPF) | 10.0.13.0/30 |
| R2 | Gi0/2 | R4 | Gi0/1 | Routé (OSPF) | 10.0.24.0/30 |
| R3 | Gi0/2 | R4 | Gi0/2 | Routé (OSPF) | 10.0.34.0/30 |
| R3 | Gi0/0 | SW5 | Gi0/1 | Trunk 802.1Q | VLAN 41, 42, 99 |
| R4 | Gi0/0 | SW6 | Gi0/1 | Trunk 802.1Q | VLAN 51, 52, 99 |
| SW1 | Fa0/23-24 | SW2 | Fa0/23-24 | EtherChannel Po1 (LACP) | Trunk |
| SW7 | Fa0/23-24 | SW8 | Fa0/23-24 | EtherChannel Po2 (PAgP) | Trunk, VLAN 30, 99 |
| SW3 | Fa0/21 | SW1 | à compléter | Trunk | VLAN 10, 20, 99 |
| SW3 | Fa0/22 | SW2 | à compléter | Trunk | VLAN 10, 20, 99 |
| SW4 | Fa0/21 | SW1 | à compléter | Trunk | VLAN 10, 20, 99 |
| SW4 | Fa0/22 | SW2 | à compléter | Trunk | VLAN 10, 20, 99 |
| SW7 | à compléter | SW1 / SW2 | à compléter | Trunk | VLAN 30, 99 |
| SW3 | Fa0/1 – Fa0/2 | PC4, PC5 | NIC | Accès | VLAN 10, 20 |
| SW4 | Fa0/1 – Fa0/2 | PC2, PC3 | NIC | Accès | VLAN 10, 20 |
| SW5 | Fa0/1 – Fa0/2 | PC6, PC7 | NIC | Accès | VLAN 41, 42 |
| SW6 | Fa0/1 – Fa0/2 | PC8, PC9 | NIC | Accès | VLAN 51, 52 |
| SW7 | à compléter | PC0 (Server-Web) | NIC | Accès | VLAN 30 |
| SW8 | à compléter | PC1 (Server-Fichiers) | NIC | Accès | VLAN 30 |

### 🏷️ Légende

| Symbole | Signification |
|---|---|
| Trait plein | Lien simple (câble droit ou croisé) |
| Double trait en pointillés | EtherChannel (deux liens agrégés) |
| Po1 / Po2 | Port-channel (Po1 en LACP, Po2 en PAgP) |
| Cadre vert | Agences (A et B) |
| Cadre orange | Siège et datacenter |
| DHCP | Adresse IP obtenue automatiquement |

### 🔁 Redondance du réseau

- **Anneau de routeurs** : R1 – R2 – R4 – R3 – R1. OSPF recalcule le chemin si un lien tombe.
- **Boucles de couche 2** : SW1 et SW2 sont reliés entre eux et aux switchs d'accès.
  **Rapid-PVST+** bloque un lien par boucle. SW1 est root pour les VLAN 10, 30 et 99,
  SW2 est root pour le VLAN 20. On vérifie avec `show spanning-tree`.
- **Passerelle** : HSRP donne une adresse virtuelle (VIP) qui reste joignable si un routeur tombe.

---

## 📖 Scénario

Une entreprise possède un **siège**, deux **agences** et un **datacenter**.
Le siège est organisé en 3 VLAN (Direction, Administration, Serveurs) plus un VLAN de gestion.
Chaque agence a ses propres VLAN et son routeur. Les quatre routeurs sont reliés en anneau
et échangent leurs routes avec OSPF. La charge de la passerelle est répartie entre R1 et R2.

### 🎯 Objectifs
- ✅ Segmenter chaque site en VLAN avec trunks 802.1Q (VLAN natif 99)
- ✅ Agréger les liens avec **EtherChannel** (LACP et PAgP)
- ✅ Sécuriser la couche 2 : **Rapid-PVST+**, PortFast, BPDU Guard, port-security
- ✅ Router entre VLAN avec **router-on-a-stick**
- ✅ Distribuer les IP avec **DHCPv4** (siège réparti sur R1 et R2, une plage par agence)
- ✅ Garantir la passerelle du siège avec **HSRP**
- ✅ Router avec **OSPFv2 zone unique** sur un anneau de routeurs
- ✅ Sécuriser l'administration en **SSH**

---

## 🖥️ Équipements

| Équipement | Nom | Rôle |
|---|---|---|
| 🔀 Routeur | R1 | Siège : HSRP actif VLAN 10, 30, 99 (priorité 110), DHCP .11 à .130, OSPF router-id 1.1.1.1 |
| 🔀 Routeur | R2 | Siège : HSRP actif VLAN 20 (priorité 110), DHCP .131 à .254, OSPF router-id 2.2.2.2 |
| 🔀 Routeur | R3 | Agence A : router-on-a-stick VLAN 41, 42, 99, DHCP, OSPF router-id 3.3.3.3 |
| 🔀 Routeur | R4 | Agence B : router-on-a-stick VLAN 51, 52, 99, DHCP, OSPF router-id 4.4.4.4 |
| 🔁 Switch | SW1 | Distribution, root STP VLAN 10, 30, 99, Po1 (LACP) |
| 🔁 Switch | SW2 | Distribution, root STP VLAN 20, Po1 (LACP) |
| 🔁 Switch | SW3, SW4 | Accès siège |
| 🔁 Switch | SW5 | Accès agence A |
| 🔁 Switch | SW6 | Accès agence B |
| 🔁 Switch | SW7, SW8 | Datacenter, Po2 (PAgP) |
| 💻 PC / Serveurs | PC0 à PC9 | Postes et serveurs (voir tableau ci-dessous) |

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

---

## 📊 Plan d'adressage

| Réseau | Adresse | Usage |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | Direction (DHCP), VIP HSRP .1 |
| VLAN 20 | 192.168.20.0/24 | Administration (DHCP), VIP HSRP .1 |
| VLAN 30 | 192.168.30.0/24 | Serveurs (statique), VIP HSRP .1 |
| VLAN 99 | 192.168.99.0/24 | Gestion du siège, VIP HSRP .1 |
| VLAN 41 | 192.168.41.0/24 | Agence A (DHCP), passerelle R3 .1 |
| VLAN 42 | 192.168.42.0/24 | Agence A (DHCP), passerelle R3 .1 |
| VLAN 99 (A) | 192.168.43.0/24 | Gestion agence A |
| VLAN 51 | 192.168.51.0/24 | Agence B (DHCP), passerelle R4 .1 |
| VLAN 52 | 192.168.52.0/24 | Agence B (DHCP), passerelle R4 .1 |
| VLAN 99 (B) | 192.168.53.0/24 | Gestion agence B |
| R1 – R2 | 10.0.12.0/30 | Lien OSPF |
| R1 – R3 | 10.0.13.0/30 | Lien OSPF |
| R2 – R4 | 10.0.24.0/30 | Lien OSPF |
| R3 – R4 | 10.0.34.0/30 | Lien OSPF |

| Équipement | Adresse de gestion / statique |
|---|---|
| SW1 / SW2 (VLAN 99) | 192.168.99.11 / .12 |
| SW3 / SW4 (VLAN 99) | 192.168.99.13 / .14 |
| SW7 / SW8 (VLAN 99) | 192.168.99.17 / .18 |
| SW5 (VLAN 99) | 192.168.43.2 |
| SW6 (VLAN 99) | 192.168.53.2 |
| HSRP (chaque VLAN du siège) | VIP .1, R1 .2, R2 .3 |
| Server-Web | 192.168.30.10 |
| Server-Fichiers | 192.168.30.11 |

**DHCP du siège :** R1 distribue de .11 à .130 et R2 de .131 à .254 (plage répartie entre les deux routeurs).

---

## ⚙️ Configurations

Les fichiers complets sont dans le dossier [`configs/`](configs/) :
`R1.txt` à `R4.txt` et `SW1.txt` à `SW8.txt`.

<details>
<summary>🔧 Exemple : R1 (HSRP + DHCP + OSPF, extrait)</summary>

```cisco
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.10.131 192.168.10.254
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 1000
 passive-interface default
 no passive-interface gigabitEthernet0/1
 no passive-interface gigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
```
</details>

> 🔐 Identifiants du TP : console `cisco`, enable secret `class`, SSH `admin` / `cisco123`
> (usage pédagogique uniquement).

---

## 🧪 Tests

| Test | Commande | Résultat attendu |
|---|---|---|
| VLAN actifs | `SW1# show vlan brief` | VLAN 10, 20, 30, 99 |
| EtherChannel | `SW1# show etherchannel summary` | Po1 (SU, LACP) ; Po2 (SU, PAgP) sur SW7 |
| Root STP | `SW1# show spanning-tree` | SW1 root VLAN 10, 30, 99 ; SW2 root VLAN 20 |
| HSRP | `R1# show standby brief` | R1 actif VLAN 10, 30, 99 ; R2 actif VLAN 20 |
| DHCP | `R1# show ip dhcp binding` | Baux du siège dans la plage .11 à .130 |
| OSPF | `R1# show ip ospf neighbor` | Voisins R2 et R3 en FULL |
| Routes | `R1# show ip route ospf` | Routes vers les agences A et B |
| Même VLAN | `ping` PC4 → PC2 | Réponse OK |
| Inter-VLAN | `ping` PC4 → PC5 | Réponse OK |
| Inter-sites | `ping` PC4 → PC8 | Réponse OK (via OSPF) |
| Datacenter | `ping` PC6 → Server-Web | Réponse OK |
| Panne d'un lien | Éteindre R3 – R4, puis `ping` PC6 → PC8 | Réponse OK par l'autre côté de l'anneau |
| Panne d'un routeur | Éteindre R1, puis `ping` PC4 → 192.168.10.1 | R2 devient actif, réponse OK |
| SSH | `ssh -l admin 192.168.99.11` | Connexion acceptée |

---

## 🔧 Défis de dépannage

Casse un élément à la fois, puis retrouve la panne avec les commandes `show` :
1. Change le mode d'un côté de l'EtherChannel Po1 (`on` à la place de `active`).
2. Retire le VLAN 30 de la liste du trunk vers SW7.
3. Retire un `network` dans OSPF sur R4.
4. Mets un VLAN natif différent des deux côtés d'un trunk (99 d'un côté, 1 de l'autre).
5. Retire `standby 20 preempt` sur R2, éteins R2 puis rallume-le : qui est actif ?

---

## 💡 Points clés

| 🔑 Concept | 📖 Explication |
|---|---|
| EtherChannel | Agrège plusieurs liens physiques en un lien logique (LACP ou PAgP) |
| Rapid-PVST+ | Convergence rapide du STP, root choisi par VLAN pour répartir la charge |
| Router-on-a-stick | Une interface physique découpée en sous-interfaces 802.1Q |
| HSRP | Une adresse IP virtuelle partagée par deux routeurs, l'un actif et l'autre en secours |
| DHCP réparti | Deux routeurs se partagent la plage d'un même réseau, sans doublon d'adresse |
| OSPF en anneau | Chemins redondants : si un lien tombe, le calcul bascule sur l'autre côté |
| OSPF passive-interface | Évite d'envoyer des Hello vers les LAN d'utilisateurs |
| Port-security | Limite les adresses MAC autorisées sur un port d'accès |

---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant — Réseau Informatique et cybersécurité, Pigier Bénin
📡 Préparation CCNA 200-301
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
