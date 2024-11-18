# Introduction
Dans ce laboratoire, nous avons fait la reconfiguration de l’espace de stockage dans un environnement Proxmox. Cette documentation décrit les étapes réalisées, les observations et problèmes rencontrés lors de la création et de la gestion de différents types de stockage (ZFS, Directory). En raison d'un problème, certaines parties du travail n'ont pas pu être complétées intégralement.

# Objectifs
- Supprimer le stockage ZFS existant.
- Configurer un nouveau stockage de type Directory pour les machines virtuelles (VMs).
- Créer un dossier dédié pour les images ISO et le lier au système.

## 1. Situation Initiale : ZFS Rempli
L’espace de stockage ZFS existant était rempli, comme le montre l’image ci-dessous. Ce stockage devait être libéré pour permettre une reconfiguration.

![image](https://github.com/user-attachments/assets/d2d8747d-0013-41b6-ac78-2c1de29adcb7)

## 2. Suppression du ZFS
Après avoir identifié que le ZFS était saturé, nous avons procédé à sa suppression. Une fois vidé, le ZFS est apparu comme suit dans l’interface Proxmox, prêt à être reconfiguré.

![image](https://github.com/user-attachments/assets/6724f250-a1d4-4c8a-be52-17f1299f75be)

## 3. Création d’un Nouveau Directory
Un nouveau stockage de type Directory a été configuré pour héberger les machines virtuelles. Les étapes incluent :

- Sélection du disque approprié (/dev/vdc1).
- Définition du système de fichiers (XFS).
- Nomination du stockage comme VMs.

![image](https://github.com/user-attachments/assets/3bb05749-5a8d-445f-b059-8f00fbb8b034)

## 4. Création d’un Dossier pour les Images ISO
Un dossier supplémentaire nommé ISO a été créé spécifiquement pour stocker les images ISO nécessaires aux installations des systèmes d’exploitation. Ce dossier a été ajouté avec les paramètres suivants :

- Répertoire : /mnt/pve/ISO
- Type de contenu : ISO image
- Activé pour le nœud hyp-stu-211.

![image](https://github.com/user-attachments/assets/924b22b7-0940-4dc4-8f73-cf44824763bf)

## 5. Anomalie ISO Marqué comme Rempli
Après avoir configuré le dossier ISO, une anomalie a été détectée. Le dossier est marqué comme rempli à 85,14 % (5,87 Go sur 6,90 Go) dans l’interface Proxmox, alors qu’aucune image ISO n’y a été ajoutée.

![image](https://github.com/user-attachments/assets/b3d8e786-381c-413a-bba1-08c2543291e3)

# Hypothèse sur l’anomalie
L’espace indiqué pourrait résulter d’une mauvaise configuration, nous avons vérifié chaque dossier contenu dans le système pour trouver une solution au problème mais rien ne semble expliquer l'origine de la saturation de l'espace de stockage du dossier.
Aucune autre étape (telles que l’ajout de fichiers ISO ou la création de machines virtuelles) n’a pu être effectuée en raison de cette limitation.