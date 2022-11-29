# Introduction  
Nous allons ici installer un active directory dans un domain controller. 
Un domain controller (DC) est un serveur qui, comme son nom l'indique, contrôle les utilisateurs d'un domain en gérant notamment l'authentification des utilisateurs.  
C'est aussi dans ce domain controller qu'est héberger l'active directory (AD), une base de données dans lequel sont répertorié toutes les ressources du réseaux, les utilisateurs et les différents accès. Ainsi les utilisateurs peuvent facilement trouver les ressources partagés et les admirateurs peuvent modérer et sécuriser le domain.
# Prérequis
Avant de commencer nous allons devoir faire quelques modification à notre infrastructure pour que le port 101 serve à gérer le résau et le 103 serve à la communication des nos futures machines vers notre ESX.
## Connectez la VM de votre ESX sur le nouveau port group ‘EsxStudents’
Ici nous paramétrons notre ESX pour que toutes les communications entre lui et l'ESX qui l'héberge passent par le port group ‘EsxStudents’, qui est un group port en mode trunk.  

Sur la machine contenant notre ESX (pas celle qui se trouve dans le cluster) faite:  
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
## Changez les paramètre du réseau de management de vos esx pour le mettre dans le VLAN 101

## Créez un port group ‘ServersStudents’ sur vos hôtes ESX avec le VLAN ID 103
## Modifiez votre vswitch pour autoriser les trois stratégies de sécurité
# Installation d’un Domain Controller sur Windows Server

# Gestion de l’AD avec la console ADUC

aller sur vm -> webconsole    
Configure réseau management
![image](https://user-images.githubusercontent.com/62069633/200620175-143541be-8cac-4d37-8a17-0fec41b81164.png)
![image](https://user-images.githubusercontent.com/62069633/200620241-cfda7c61-1254-44f9-af6f-c160dbf820c8.png)
  
choisir vlan 101  
![image](https://user-images.githubusercontent.com/62069633/200620327-42346a18-606d-4c23-97cc-06725e5e8760.png)

settings machine -> port machine -> virtuel ExStudents  
![image](https://user-images.githubusercontent.com/62069633/200625186-655c97b2-318f-40ac-8646-53820a5baffd.png)
![image](https://user-images.githubusercontent.com/62069633/200625051-35272f8f-af02-4b09-8eeb-55e0f6af42a8.png)

aller dans le esxi mise en réseau -> virtual switch (normalement managment network dans 101) -> Vm network -> mettre 103  
Puis aller dans sécurité et accepter tout  