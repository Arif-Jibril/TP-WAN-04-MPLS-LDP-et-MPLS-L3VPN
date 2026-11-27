# TP-WAN-04-MPLS-LDP-et-MPLS-L3VPN

## Étape 1 — Activation du cœur MPLS et LDP

LDP est configuré pour utiliser l'interface Loopback0 de chaque routeur comme identifiant unique. Le protocole est activé exclusivement sur les liens d'infrastructure internes.

**Preuves de fonctionnement LDP :**
> ![image](https://hackmd.io/_uploads/HkDeRHCsze.png)


> ![image](https://hackmd.io/_uploads/H14CASRiMx.png)
> ![image](https://hackmd.io/_uploads/rJQWJIRsMe.png)




## Étapes 2 & 3 — Isolation VRF et MP-BGP (VPNv4)

Pour isoler les clients, les VRF `CLIENT-A` et `CLIENT-B` sont créées sur les Provider Edges (R1 et R4) avec des RD (Route Distinguisher) et RT (Route Target) distincts. La propagation des routes se fait via une session iBGP VPNv4 entre R1 et R4.

**Preuves de fonctionnement VRF et BGP :**
> ![image](https://hackmd.io/_uploads/SyWEyIRozl.png)


> ![image](https://hackmd.io/_uploads/Sy4I1IAoze.png)


> ![image](https://hackmd.io/_uploads/BkhdkUAoMg.png)


## Étape 4 — Tests de bout en bout et commutation d'étiquettes

Les routeurs P (Provider) du cœur ignorent tout des routes clients (BGP-free core), ils commutent uniquement via les étiquettes MPLS.

**Validation du transport client :**
> ![image](https://hackmd.io/_uploads/rygAkL0oGx.png)


## Étape 5 — Mise en place d'un Extranet

Un service partagé (VRF `SERVICES` avec RD `65001:99`) est configuré sur R1 pour offrir un accès DNS (`10.0.203.53`) aux deux clients. 


**Problématique du chevauchement d'IPs dans un Extranet :**
Lors du test depuis le Client B (`ping vrf CLIENT-B 10.0.203.53 source Lo202`), le ping échoue. 
*Explication :* La VRF `SERVICES` importe les routes de la VRF A (RT 1) et de la VRF B (RT 2). Ces deux clients utilisant le même sous-réseau exact (`192.168.7.0/24`), la VRF SERVICES reçoit deux routes identiques mais avec des RD différents. BGP ne peut installer qu'un seul "meilleur chemin" dans la table de routage IPv4 de la VRF SERVICES (généralement la première apprise). Le serveur DNS ne sait donc répondre qu'à un seul des deux clients. En production, ce conflit se résout par la mise en place de **NAT (Network Address Translation)** à la frontière de l'extranet.
