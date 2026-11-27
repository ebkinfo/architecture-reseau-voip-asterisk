# Architecture Réseau Multi-VLAN & Téléphonie sur IP (SAE 1.2)

Ce projet a été réalisé en binôme (avec mon camarade de promotion) dans le cadre de la **SAE 1.2** en première année de **BUT Réseaux & Télécommunications** à l'IUT de Vélizy-Rambouillet.

## Objectifs du projet
* Segmentation du réseau local en trois VLANs : **VLAN 13 (Data)**, **VLAN 23 (VoIP)** et **VLAN 33 (Management)**.
* Configuration du routage inter-VLAN, du filtrage par **ACLs** et de la translation d'adresses (**NAT/PAT**) sur un routeur Cisco (`Gandalf` / `RO_AE`).
* Configuration de la commutation, des liens *Trunk* 802.1Q et de l'administration sécurisée en **SSHv2** sur un commutateur Cisco (`SR1` / `SW_AE`).
* Déploiement d'un serveur de téléphonie IP **Asterisk** (PJSIP) sous Ubuntu Server et enregistrement de postes SIP Grandstream.
* Validation de l'infrastructure via cahier de recette (`ping`, `traceroute`, `ss`, `nmap`) et analyse de trames sous **Wireshark** (ICMP, SIP, RTP).

## Contenu du dépôt
* **`Talajait-Beji-SAE12.pdf`** : Dossier technique d'exploitation complet regroupant l'architecture, le plan d'adressage, le cahier de recette, l'analyse des captures Wireshark ainsi que les configurations complètes en annexe.
* **`startup-config-routeur.txt`** : Configuration complète (`running-config` / `startup-config`) du routeur Cisco `Gandalf`.
* **`startup-config-switch.txt`** : Configuration complète (`running-config` / `startup-config`) du commutateur Cisco `SR1`.
