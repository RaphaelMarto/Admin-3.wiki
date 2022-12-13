# Introduction  
Nous allons ici installer un active directory dans un domain controller. 
Un domain controller (DC) est un serveur qui, comme son nom l'indique, contrôle les utilisateurs d'un domain en gérant notamment l'authentification des utilisateurs.  
C'est aussi dans ce domain controller qu'est hébergé l'active directory (AD), une base de données dans lequel sont répertoriées toutes les ressources du réseau, les utilisateurs et les différents accès. Ainsi les utilisateurs peuvent facilement trouver les ressources partagées et les admirateurs peuvent modérer et sécuriser le domaine.
# Prérequis
Avant de commencer nous allons devoir faire quelques modifications à notre infrastructure pour que le port 101 serve à gérer le réseau et le 103 serve à la communication de nos futures machines vers notre ESX.
## Connectez la VM de votre ESX sur le nouveau port group ‘EsxStudents’
Ici nous paramétrons notre ESX pour que toutes les communications entre lui et l'ESX qui l'héberge passe par le port group ‘EsxStudents’, qui est un group port en mode trunk.  

Sur la machine contenant notre ESX (pas celle qui se trouve dans le cluster) faite :  
Action -> modifier les paramètres  
<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/204519744-886d0a0e-ce5d-47cf-9d79-d0e073cb4fdf.png) 

</details> 
Ensuite dans "Adaptateur réseau 1" sélectionner "Parcourir" Et choisissez "EsxStudents"  

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/204519873-b4d6a24e-c0c8-484c-98fc-234c489faa05.png)

![image](https://user-images.githubusercontent.com/62069633/204519942-885bc07d-9a2a-4b3d-981d-ebd8f41b73f7.png)

</details>  

## Changez les paramètres du réseau de management de vos esx pour le mettre dans le VLAN 101  
Connectez-vous à l'adresse IP indiqué par votre ESX quand vous ouvrez une console web dessus.
Allez dans "Mise en réseau" -> "Groupes de ports" -> "Managment Network" -> "Action" -> "Modifier les paramètres" et dans "ID du VLAN" mettez 101  

## Créez un port group ‘ServersStudents’ sur vos hôtes ESX avec le VLAN ID 103  
Faites pareil pour modifier le groupe de port "VM network" mais mettez 103 dans "ID du VLAN" et renommez le "ServerStudents"  

## Modifiez votre vswitch pour autoriser les trois stratégies de sécurité
Pour ce faire, toujours sur l'application web du ESX, dans : "Mise en réseau" -> "Commutateurs virtuels" -> "vSwitch0" -> "Modifier les paramètres" -> "Sécurité", cochez "Accepter" pour les trois stratégies et enregistrer les modifications.  

# Installation d’un Domain Controller sur Windows Server  
## Installation de la VM
Nous allons maintenant installer un Domain Controller qui nous servira à contrôler notre futur parc de machines. Un Domain Controller étant en réalité un simple serveur nous allons tout d'abord créer une VM avec comme OS Windows Server.  
Pour ce faire, sur l'application web du ESX, aller dans "Machines virtuelles" et cliquer sur "Créer/Enregistrer une VM".  
Dans le premier menu laisser tout par défaut.  
Dans le deuxième menu renseigner :  
- Nom : DC
- Compatibilité : Machine virtuelle ESXI 7.0 U2
- Famille : Windows
- Version: Microsoft Windows Server 2022 (64bits)  

Dans le troisième menu sélectionner le Datastore 6.  
Dans le quatrième menu aller dans "ISO" et sélectionner le fichier "SERVER_EVAL_x64FRE_en-us.iso" et renseigner ensuite les caractéristiques du matériel virtuel :  
- CPU: 2  
- Mémoire : 2Go  
- Disque dur 1: 60Go  
- Adapteur réseau 1: ServersStudents (ne pas oublier de cocher la case "Connecter")  
Dans le cinquième menu accepter valider.

Lancer ensuite la machine. Paramétrez comme vous voulez la machine (langue, clavier, ...) mais lorsque vous arrivez sur la fenêtre "Microsoft Server Operating System Setup", choisissez bien "Windows Server 2022 Standard Evaluation **(Desktop Experience)**" qui est la version avec l'interface graphique.  
Continuez ensuite l'installation classique jusqu'à la fin (mdp: ).
<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207154901-27d9caa5-1a89-4824-a2ac-3cb8bd320f84.png)

![image](https://user-images.githubusercontent.com/62069633/207154907-2c1122f8-06e1-4bc1-b891-15afc0d92024.png)

![image](https://user-images.githubusercontent.com/62069633/207154939-c510273c-37de-4ce4-a5be-a7fba8612ca6.png)

![image](https://user-images.githubusercontent.com/62069633/207154950-80fd31ef-855d-4fed-b7c2-ae44619d9f4d.png)

![image](https://user-images.githubusercontent.com/62069633/207154966-e32965ce-059f-4499-aad3-08acc6afe9e5.png)

![image](https://user-images.githubusercontent.com/62069633/207154985-1ef052a8-9944-4055-a8c1-83d60bfc51fe.png)

</details>  

## Configuration du DC  
Pour que notre Windows server deviennent réellement un DC il va falloir le configurer comme tel. Pour ce faire :  

### Installer VMware Tools
VMware Tools permet de débloquer de nouvelles fonctionnalités pour un meilleur management et performance graphique.
Vous pouvez allez dans vcenter sur la vm désirer et cliquer sur monter VMware Tools. Puis allez sur la vm dans "DVD Drive" se trouve le dvd VMware Tools, il vous suffit alors de double-cliquer dessus pour lancer l'installation. Dans la fenêtre "Sélectionner le type d'installation" rester sur Typique et cliquer sur suivant. À la fin de l'installation n'oubliez pas de redémarrer le système comme demandé. 

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207155098-05ebe99b-26a2-4602-89ce-f364ce680a79.png)

![image](https://user-images.githubusercontent.com/62069633/207154726-fe4c080a-d744-453b-b300-ba05e1d502e1.png)

![image](https://user-images.githubusercontent.com/62069633/207154871-f3595098-f7c9-4436-bbfc-c9e6bac8f7e4.png)

![image](https://user-images.githubusercontent.com/62069633/207154883-a0c6254b-84e8-4ecd-a698-2d05cc64c8d1.png)
</details>  
### Changer le nom du serveur  

Pour se faire faite un clic droit sur le logo Windows en bas à gauche puis aller dans "System".  
Aller ensuite dans "About" -> "Rename this PC" et renommez le en DC-24.

### Configurer le bon fuseau horaire  

Pour se faire faite un clic droit sur le logo Windows en bas à gauche puis aller dans "Parameter".
Dans "Time & Langage" -> "Date & Time" choisissez le fuseau horaire correspondant à Brussels soit UTC+01:00.

### Configurer l'adresse IP  

Faite un clic droit sur l'icône de connexion Ethernet en bas à droite ![image](https://user-images.githubusercontent.com/62069633/204578759-22bfd2ba-a84a-43c5-b6ce-f5ec622f0ab3.png) et cliquer sur "open parameter". De là cliquer sur "Properties" et renseigner l'IP (10.128.3.140) et la passerelle par défaut (10.128.3.1).

### Configurer des rôles du AD  
Maintenant on va configurer le server pour qu'ils remplissent les différents rôles qu'on lui demande.  
Pour se faire ouvrer l'application "Server Manager" en appuyant sur la touche windows -> écrire "Server Manager" -> enter.  
Maintenant aller sur "Manage" -> "Add Roles and Features".  
Dans la fenêtre "Installation Type" sélectionner "role-based".  
Dans la fenêtre "Server Rôles" cochez la case "Active Directory Domain Service", "DHCP Server" et "DNS Server". Lorsque vous cocherez une case une fenêtre apparaîtra cochez alors la case "Include management tools" et appuyer sur "Adds features".  
Toujours sur la même page déroulée le menu "File and storage Services" -> "File an iSCSI Services" -> cocher "DFS Namespaces" et "DFS Repliation".  
Ensuite faite Next jusqu'à voir le bouton "Install" et terminé l'installation des différents modules sélectionnés. 

<details>
<summary>Photos : </summary>

![Capture d’écran 2022-12-13 145548](https://user-images.githubusercontent.com/92374387/207351581-c9bfa96b-5d62-4700-924d-a4847786443d.png)

![Capture d’écran 2022-12-13 145729](https://user-images.githubusercontent.com/92374387/207351480-0b3fd5a6-cfe1-45ec-b35f-b0c7e8f121fa.png)

![Capture d’écran 2022-12-13 145804](https://user-images.githubusercontent.com/92374387/207351366-cd3b56c8-76ac-4848-874e-60a7ca1ddb38.png)

</details>  

### Promotion du server en Domain Controller

Toujours sur l'application "Server Manager" cliquer sur le drapeau jaune en haut à droite et sélectionner "Promote server to domain controller".  
Cliquer ensuite sur "add a new forest" et entrer le nom de domaine (ici L2-4.lab).  
Faite Next et sélectionné "DNS", "GC" et mettez un mot de passe.

<details> 
<summary> Qu'est-ce qu'un GC? </summary>  

Un GC ou Catalogue Global, fournit un catalogue de tous les objets de chaque domaine d'une forêt et permet donc une recherche plus rapide des objets.

</details> 

Faites Next jusqu'à arriver au bouton "Install" et normalement le serveur devrait redémarrer à la fin de l'installation.


# Gestion de l’AD avec la console ADUC

Pour accéder à la console ADUC aller dans l'application "Server Manager" aller dans "Tools" -> "Active Directory Users and Computers". 
<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207136466-754ad61c-685e-43ce-bdb0-aeabde8c57f0.png)

</details>  

## Création de nouvelles OU

Dans la console ADUC faites un clic droit sur votre domaine précédemment créé et sélectionné "New" -> "Organisational Unit". Nommer le "utilisateurs" puis recommencer l'opération deux fois en nommant l'OU "groupes" puis en la nommant "ordinateurs".
<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207136569-e43783d3-c0af-46cd-924e-8ef41d80201b.png)

![image](https://user-images.githubusercontent.com/62069633/207136591-46e25415-814b-459a-be1d-e2a285f7765a.png)

</details>  
<details> 
<summary> Qu'est-ce qu'un OU? </summary>  

Un OU ou Organisational Unit se comporte comme un répertoire et contient des utilisateurs, des groupes et des ordinateurs.

</details> 

## Création d’un nouvel utilisateur
Dans la console ADUC faites un clic droit sur l'OU "utilisateur" -> "New" -> "User".  
Entrer maintenant les données de votre utilisateur puis faites "Next" et donner lui un mot de passe par défaut et cochez la case "User must change password si cela vous semble approprié".  

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207136975-09d25589-8a18-4da4-9ec0-1f2cef578d56.png)

![image](https://user-images.githubusercontent.com/62069633/207136983-77c9dec1-1021-4a3f-abc9-4345ce953cbb.png)

![image](https://user-images.githubusercontent.com/62069633/207136991-eb41c4c3-eee9-4ae4-b384-1886c7e94b0f.png)

</details>  

## Création d'un nouveau groupe  
Dans la console ADUC faites un clic droit sur l'OU "groupes" -> "New" -> "Group". 
Entrer le nom du groupe et laisser le reste des options par défaut.
<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207137439-db630869-d377-4a24-92d6-f2d2ae5e6129.png)

![image](https://user-images.githubusercontent.com/62069633/207137453-5ce4794a-c0a2-4bb0-a4a2-c8abeb09b35e.png)

</details> 

## Ajout d'un utilisateur dans un groupes
Dans la console ADUC aller dans l'OU "utilisateurs" puis faites un clic droit sur votre utilisateur -> "Add to a group...".  
Sélectionner maintenant le groupe auquel vous voulez assigner votre user en vous aidant de l'outil de recherche.  

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/92374387/207323512-880d278b-1128-46d6-baee-fc0581931d69.png)

![image](https://user-images.githubusercontent.com/92374387/207323498-fe70666a-43dd-460e-81a6-66131de38942.png)

![image](https://user-images.githubusercontent.com/62069633/207138241-49a3430f-3b97-46d6-8e7a-e0308f727cd3.png)

</details> 

## Ajouter un poste client dans le sous-réseau de l'AD[^1]
Créer une nouvelle VM avec VMWare tools comme vu plus haut dans ["Installation de la VM"](https://github.com/RaphaelMarto/Admin-3/wiki/Labo-4%3A-Installation-et-param%C3%A9trage-d%27un-active-directory/_edit#installation-de-la-vm).
Ensuite pour la connecter au domaine faite "windows" -> taper "Advanced system settings" -> "Computer Name" -> "Change" -> cocher ensuite la case "domain" et rentrer le nom de votre domaine.  

Ensuite connectez-vous avec le compte précédemment créer. L'ordinateur vous demandera ensuite un redémarrage que vous devrez effectuer.

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/207157210-423ea3f7-2043-49dd-b3d4-0426b8eec776.png)

![image](https://user-images.githubusercontent.com/62069633/207157106-ac2f4936-035e-4f77-8e96-6179abdb5d7b.png)

![image](https://user-images.githubusercontent.com/62069633/207157118-eddaf210-0401-4aa3-bb2f-ac164f6fd2ff.png)

![image](https://user-images.githubusercontent.com/62069633/207157131-c660fd1e-edf1-4e88-b08b-2b357d156c22.png)

![image](https://user-images.githubusercontent.com/62069633/207157145-f76953bd-fcc4-4f70-a44b-8b9809f09bb7.png)


</details> 

# Modifier la politique de mots de passe  
Commencer par aller sur votre DC puis faites "windows" -> tapper "gpmc.msc" -> enter.  
Aller ensuite dans "Forest: _votre domaine_" -> "Domains" -> "_Votre domaine_" -> clic droit sur "Default Domain Policy" -> "Edit" -> "Security Setting" -> "Account Policies" -> "Password Policiy" -> Changer la Policy comme vous le désirer.  

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/92374387/207319469-8efa721c-426a-4d42-82e2-2fc7b99e76b1.png)

![image](https://user-images.githubusercontent.com/92374387/207319523-e3ec8d03-eaa4-4b0a-915c-b9509e652e33.png)

![image](https://user-images.githubusercontent.com/92374387/207319903-40076744-8dda-4134-9097-1e03313cf925.png)

![image](https://user-images.githubusercontent.com/92374387/207319936-46b1e70a-0ef4-436f-9d82-46084adf4eba.png)


</details> 

# Connexion par VPN  
## Sur l'AD
Pour active le RDP [^2] sur l'AD aller dans l'application "Server Manager" -> "Local Server".
Cliquer sur le "Disabled" à côté de "Remote Desktop".  
Aller dans "Remote" et cocher "Allow remote connexions to this computer"
Puis ajouter les utilisateurs qui peuvent se connecter à distance par défaut seul l'administrateur peut se connecter.

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/92374387/207320566-c44ce8eb-ac08-4d13-83d5-24261b51b280.png)

![image](https://user-images.githubusercontent.com/92374387/207320596-535b5be6-908d-45d8-9c6f-e74f18a00c3f.png)

![image](https://user-images.githubusercontent.com/92374387/207320632-43ca2552-99ea-4c1b-8d3b-7918685cdd9d.png)
</details>

## Sur l'ordinateur d'un utilisateur
Taper RDP pour ouvrir l'onglet de connexion à distance entrée l'ip de la machine et le nom de l'utilisateur pour se connecter.
(dans notre cas il faut une machine où le VPN est configuré et lancer)

<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/92374387/207320665-79e9a4a5-364d-4289-91b4-c31677987d46.png)

![image](https://user-images.githubusercontent.com/92374387/207320679-247b665f-ee23-4288-89c3-b878e27d595c.png)

![image](https://user-images.githubusercontent.com/92374387/207320691-949bb5c6-fd32-4ba2-b05f-14eb0b7ab011.png)

![image](https://user-images.githubusercontent.com/92374387/207320716-892afe7b-3a10-4b2c-bf7a-5ada0e52ff70.png)

</details> 


[^1]: Ceci est réaliser avec l'os Server car pas d'OS de Windows "normal" à disposition.

[^2]:  Remote Desktop Protocol (RDP) est un protocole qui permet à un utilisateur de se connecter sur un serveur exécutant Microsoft Terminal Services. -Wikipédia
