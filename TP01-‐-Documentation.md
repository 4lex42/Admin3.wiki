# Auteurs
ALEX Laroy

YASSA Wasiq

# Date de Rédaction

24/10/2024

# Introduction
Dans le cadre de ce laboratoire, j'ai découvert et manipulé Proxmox Virtual Environment, un hyperviseur "bare metal" avec une interface graphique tournant sur Debian. Mon objectif était de construire une infrastructure virtuelle complète.

# Infrastructure
![image](https://github.com/user-attachments/assets/d434e0ec-fe69-4674-a1a0-989009c14082)

## Groupe
Nous formons le groupe 21, composé de Alex Laroy et Yassa Wasiq.

# Installation de Proxmox
## Vérification avant de commencer l'installation de Proxmox
- Ma connexion réseau était sur le réseau de l'EPHEC.
- J'étais bien inscris dans un groupe
- J'ai bien choisi le Realm "Proxmox VE authentification server"
![Capture_decran_2024-10-24_110955](https://github.com/user-attachments/assets/859fa0f0-bbe9-413a-8375-afc32ec4f4a7)
## Installation
- Lors de l'installation, choisir le disque de 8Go.
- J'ai configuré l'IP avec l'adresse IP 172.16.0.21/24
- La passerelle est 172.16.0.1
- Le DNS est 1.1.1.1
- Le FQDN est hyp-stu-211.ephec.lab 

## Post-installation
- J'ai effectué une connexion en remote via windows remote sur 193.190.65.82:33892
- J'ai accédé à l'interface Web de Proxmox via https://172.16.0.21:8006 via le navigateur de la machine virtuelle.

# Ma Configuration Initiale
- J'ai sélectionné mon hyperviseur hyp-stu-211 et m'y suis connecté par le bureau à distance à l’adresse ip 193.190.65.82:33892
![Capture_decran_2024-10-24_111138](https://github.com/user-attachments/assets/3f05c826-d1d0-4229-9c4d-6f4d898c5c22)
- J'ai créé 2 linux Bridges en gardant leur paramètre par défaut.
- J'ai créé un volume ZFS en RAID 1 (mirror) avec les deux disques qui étaient disponibles.
![image](https://github.com/user-attachments/assets/3bb4cef1-6fa2-41d4-8e17-6ec7c8ada389)
- J'ai téléchargé une image ISO pour installer sur les VMs.
![image](https://github.com/user-attachments/assets/28f9ca9f-a7e5-45fb-a5fe-a8634f36f462)
# Création de machines virtuelles dans Proxmox
J'ai créé 3 machines virtuelles:
- Une connectée au réseau vmbr1
- Une connectée au réseau vmbr2
- Une connectée au réseau vmbr1 et vmbr2

Dans la capture suivante, on peut observer l'interface de Proxmox avec la section Network sélectionnée pour le nœud hyp-stu-211. Cette interface permet de voir les différentes interfaces réseau et leurs paramètres.
![Capture_decran_2024-10-24_111751](https://github.com/user-attachments/assets/cc13a32e-81ed-436e-af4c-97f47d539fc4)
Voici un résumé des éléments visibles:
- Interfaces réseau physiques :
enp6s18, enp6s19, etc., indiquent les cartes réseau physiques disponibles sur le serveur.
- Bridges réseau :
Plusieurs bridges (ou passerelles) sont définis, comme lan, migration, san, et vmbr0. Ces bridges permettent de relier les machines virtuelles entre elles et avec l'extérieur.

On peut observer que les 3 VMs sont bien créées à gauche sur la barre latérale et on peut observer ci-dessous, l'état des 
![Capture_decran_2024-10-24_112146](https://github.com/user-attachments/assets/12ce151c-f117-48c8-b7e8-a3ab609b68f0)

La capture suivante affiche l'état des périphériques de stockage pour les machines virtuelles. 

Voici ce que cette capture montre : 

Status : VMs - Cette section indique que tous les périphériques de stockage sont en ligne et fonctionnent correctement, sans erreurs de données connues.

Périphériques :
Le stockage est configuré en utilisant un système de fichiers en miroir, ce qui signifie que les données sont répliquées pour une meilleure tolérance aux pannes.
Les périphériques listés incluent /dev/vdb1 et /dev/vdc1, qui sont des disques assignés aux machines virtuelles.
L'état de chaque périphérique (Health) est marqué comme ONLINE, indiquant que tous les disques fonctionnent normalement, sans erreurs de lecture ou d'écriture.

![Capture_decran_2024-10-24_112008](https://github.com/user-attachments/assets/34f52ec8-d692-4cb5-a8f1-b8770f2cd957)