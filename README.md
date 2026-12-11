# Simulation d'une infrastructure réseau LAN – Cisco Packet Tracer

Conception et simulation d'une infrastructure de deux réseaux locaux reliés à un réseau distant, avec plan d'adressage IP, routage statique et services réseau (DHCP, DNS, HTTP, FTP).

> Projet réalisé en binôme dans le cadre de la **SAÉ 3.03 « Services réseau »** du BUT Informatique (IUT de Metz, Université de Lorraine).

## Architecture

```mermaid
flowchart LR
    subgraph LAN1["LAN 1 · 192.168.4.0/27"]
        PC1["PC1"] --- SW1["Switch Cisco 2960"]
        PC2["PC2"] --- SW1
    end
    subgraph LAN2["LAN 2 · 192.168.4.64/27"]
        PC3["PC3"] --- SW2["Switch Cisco 2960"]
        PC4["PC4"] --- SW2
        PC5["PC5 · IP par DHCP"] --- SW2
        SRV1["SRV1 · DHCP"] --- SW2
        SRV2["SRV2 · DNS"] --- SW2
    end
    SW1 --- R1["Routeur R1 · Cisco 4321"]
    SW2 --- R1
    R1 ---|"Liaison série /30"| R2["Routeur R2 · Cisco 4321"]
    R2 --- SRV3["SRV3 · HTTP + FTP · 142.250.201.163"]
```

## Plan d'adressage

| Réseau | Adresse | Équipements |
|---|---|---|
| LAN 1 | 192.168.4.0/27 | PC1 (.1), PC2 (.10), passerelle R1 (.30) |
| LAN 2 | 192.168.4.64/27 | SRV1 DHCP (.65), SRV2 DNS (.66), PC3 (.74), PC4 (.93), PC5 (DHCP), passerelle R1 (.94) |
| Liaison R1 – R2 | /30 (série) | R1 : 23.24.23.25, R2 : 23.24.23.26 |
| Réseau distant | 142.250.0.0/16 | SRV3 : 142.250.201.163, passerelle R2 : 142.250.255.254 |

## Ce qui a été mis en place

- **Découpage en sous-réseaux** (/27 pour les LAN, /30 pour la liaison entre routeurs) et adressage de tous les équipements.
- **Routage statique** : sur R1, route vers le réseau distant 142.250.0.0/16 ; sur R2, route vers les réseaux locaux 192.168.4.0/24.
- **DHCP** (SRV1) : attribution automatique de l'adresse, de la passerelle et du serveur DNS aux postes du LAN 2.
- **DNS** (SRV2) : résolution de `www.monsite.sae` vers le serveur web distant.
- **HTTP et FTP** (SRV3) : page web créée sur un poste client puis envoyée sur le serveur par FTP.
- **Tests** : vérification de la communication entre les réseaux par ping et accès au serveur web distant.

## Problèmes rencontrés et diagnostic

- **Routes statiques refusées** (`%Invalid next hop address`) : le prochain saut indiqué était l'adresse de l'interface du routeur lui-même. Correction en recalculant les sous-réseaux et en indiquant l'adresse série du routeur voisin.
- **Pings qui échouent entre réseaux** : vérification méthodique des passerelles, des routes et de l'état des interfaces.
- **Passerelle non reçue par DHCP** sur un poste client : diagnostic de la configuration du pool, avec une adresse statique en solution temporaire pour poursuivre les tests.

## Contenu du dépôt

- `SimulationReseaux.pkt` : la simulation complète, à ouvrir avec Cisco Packet Tracer (version 8.2 ou plus récente).
- `CompteRendu.pdf` : compte rendu de la SAÉ (architecture, plan d'adressage, services, tests et difficultés rencontrées).

## Technologies

Cisco Packet Tracer · routeurs Cisco 4321 · switchs Cisco 2960 · adressage IPv4 et sous-réseaux · routage statique · DHCP · DNS · HTTP · FTP
