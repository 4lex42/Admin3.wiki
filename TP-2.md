# Auteurs
Alex LAROY, Yassa WASIQ

# 1. Introduction
Dans ce laboratoire, nous avons configuré un cluster de deux nœuds sous Proxmox avec un SAN pour permettre une haute disponibilité et une gestion centralisée des ressources virtuelles. Ce document explique les étapes de configuration du réseau, de la création du cluster, et de la configuration du SAN, accompagnées de validations.

# 2. Préparation Réseau des Hyperviseurs
Pour permettre la communication entre les hyperviseurs et le stockage partagé, nous devons configurer les interfaces réseau et les bridges nécessaires pour le cluster et le SAN.

## 2.1 Configuration des Interfaces Réseau
Pour chaque hyperviseur, nous avons configuré les interfaces réseau (enp6s18, enp6s19, etc.) en leur attribuant les adresses IPv4/CIDR requises et en définissant le MTU adapté pour chaque connexion. Voici les écrans de configuration des interfaces réseau :

Interface enp6s18

![image](https://github.com/user-attachments/assets/dbfe0f78-ff82-4067-87ff-3297b5709d28)


Interface enp6s19

![image](https://github.com/user-attachments/assets/c78c7ef6-b529-43ac-9b38-ff42f1f56304)


## 2.2 Création des Bridges Réseau
Nous avons configuré trois bridges principaux :

Bridge LAN pour le réseau interne
Bridge Migration dédié au transfert des VMs entre hyperviseurs
Bridge SAN pour l’accès au stockage partagé
Chaque bridge est associé à une interface réseau spécifique et configuré avec une adresse IP/CIDR. Le bridge SAN a un MTU de 9000 pour optimiser les transferts de données.

Bridge LAN

![image](https://github.com/user-attachments/assets/9c8633d9-ddb4-4f2e-92b4-8a70d7fda883)


Bridge Migration

![image](https://github.com/user-attachments/assets/37d454ed-3526-4452-8b63-a1523f2b09e0)


Bridge SAN

![image](https://github.com/user-attachments/assets/e6a59299-35e6-4015-b468-55d868629cb7)


# 3. Création du Cluster Proxmox
## 3.1 Création du Cluster
Nous avons accédé à l'interface de Proxmox sur le premier hyperviseur, navigué vers Datacenter > Cluster, puis sélectionné Create Cluster. Dans cette fenêtre, nous avons renseigné le nom du cluster (cluster=21) et sélectionné le réseau de cluster pour la communication entre les nœuds.

![image](https://github.com/user-attachments/assets/dc748d43-0856-4ce0-b30f-a0c709a302be)



## 3.2 Configuration du Réseau du Cluster
Nous avons ensuite sélectionné le réseau 10.250.21.21 avec le bridge migration, dédié à la migration des machines virtuelles et à la gestion de la haute disponibilité.

![image](https://github.com/user-attachments/assets/bc9ba852-9a7b-4ea7-8572-6fc8597b01ac)


# 4. Informations de Connexion pour le Cluster
Après la création du cluster sur le premier nœud, nous avons récupéré les informations de connexion pour permettre à d'autres nœuds de rejoindre le cluster.

![image](https://github.com/user-attachments/assets/a0ec4169-0c29-4006-a7d8-ccf3160b4c43)



# 5. Rejoindre le Cluster depuis un autre Hyperviseur
Sur le second hyperviseur, nous avons accédé à Datacenter > Cluster > Join Cluster, collé les informations de connexion récupérées précédemment et saisi le mot de passe requis.
![image](https://github.com/user-attachments/assets/e8f5c743-07e5-4dc4-9202-a41f89b545ac)



# 6. Paramétrage des Options de Migration
Pour configurer la migration des machines virtuelles, nous nous sommes rendus dans Datacenter > Options > Migration Settings. Nous avons défini le réseau de migration (10.250.21.21/24) et choisi une connexion sécurisée.

![image](https://github.com/user-attachments/assets/9f82361b-10d5-40b7-a946-07e832555791)


# 7. Configuration du SAN (Storage Area Network)
## 7.1 Ajout d'un Stockage iSCSI
Pour le SAN, nous avons ajouté un stockage iSCSI via Datacenter > Storage > Add > iSCSI. Nous avons spécifié le portail (10.250.2.1) et sélectionné le target correspondant (iqn.2005-10.org.freenas.ctl:group21).

![image](https://github.com/user-attachments/assets/39790efd-db2c-40b9-9037-7dbadd0cb5ea)


## 7.2 Configuration du LVM Partagé
Après la configuration de l'iSCSI, nous avons ajouté un LVM depuis le datacenter, en sélectionnant le stockage true-nas (iSCSI) et le volume CH 00 ID 0 LUN 21, tout en activant l'option Shared pour un accès partagé aux disques.

![image](https://github.com/user-attachments/assets/310f536f-8e26-4202-be23-dc31336ec488)


# 8. Validation et Tests
## 8.1 Ping entre les Machines
Nous avons vérifié la connectivité entre les machines du cluster en utilisant la commande ping, confirmant que les nœuds peuvent communiquer sans problème.

![image](https://github.com/user-attachments/assets/fbb98aa7-24d4-4d0a-b5e6-489e07e52abe)



# 9. Conclusion
Ce laboratoire a permis de mettre en place un cluster sous Proxmox, associé à un SAN, afin d'assurer la redondance et la haute disponibilité. Grâce à cette configuration, les ressources de stockage et de calcul peuvent être partagées et migrées facilement, garantissant ainsi une tolérance aux pannes et une gestion optimale des charges.

