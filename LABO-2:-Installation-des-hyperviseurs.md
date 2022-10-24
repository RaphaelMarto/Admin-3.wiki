# Connexion au Vcenter
Par le biais de OpenVPN nous allons établir une connexion avec http://vcenter.ephec-ti.lab <br>
Entrée vos identifiant pour arriver sur le tableau de bord.<br>
![image](https://user-images.githubusercontent.com/92374387/197590740-ec011fde-366d-49e4-babe-2d9b678ff0ba.png)

# Créations des nouvelles machines
- Tout d'abord faite clic droit sur l'infra puis cliquer sur nouvelle machine virtuelle. <br>
![image](https://user-images.githubusercontent.com/92374387/197591003-503f3061-36a7-4012-914c-aa3b3adf9e8d.png)<br>

- Ensuite sélectionner créer une nouvelle machine puis donner lui un nom 

- Sélectionner le dossier et l'infra correspondent (ici student et infra-stu)

- Choisissez l'emplacement du stockage (ici vsanDatastore) <br>
![image](https://user-images.githubusercontent.com/92374387/197592156-c4acc8b5-4aeb-4803-8b5b-d12d053a429a.png)

- Sélectionner la version compatible avec la version la plus récent de ESX.

- Mais ici au lieu de faire une VM nous allons remettre une couche ESX donc sélectionner les options comme ci-dessous. <br>
![image](https://user-images.githubusercontent.com/92374387/197592787-082bb2f4-d196-43f5-994d-4c491f8622f4.png)

- Finalement allouer la puissance nécessaire (CPU, RAM,...) et choisisse votre image ISO (Qui dans notre cas ce trouve dans vsanDatastore)<br>
![image](https://user-images.githubusercontent.com/92374387/197593302-b1018171-b41c-4da6-a797-b8deee4d24a9.png)


# Paramétrages des nouvelles machines

- Une fois la machine installer et lancer rentrée dans les paramètres en appuyant sur F2

- Puis allez dans network management

- Finalement changer l'adresse ip , masque ip et la gateway par défaut <br>

![image](https://user-images.githubusercontent.com/92374387/197595074-c481a865-25e1-4b14-9336-260e3e36efda.png)


# Création du nouveau cluster

- Clic droit sur DC-Student <br>

![image](https://user-images.githubusercontent.com/92374387/197595295-c3265350-2970-4aa8-a795-1f7168b23e84.png) 

- Puis cliquer sur crée un nouveau cluster

- Donner lui un Nom et activer DRS et HA

- Enfin ajouter vos 2 machine au cluster, en fessant clic droit sur votre cluster puis en remplissant les info nécessaire <br>

![image](https://user-images.githubusercontent.com/92374387/197595724-4a117bd4-adee-48fe-a3bc-876d2114adb9.png)


# Questions
## 1. Quelle est la différence entre le clone de machines et les templates dans vcenter? Pourquoi les templates n'ont pas été utilisé dans ce cas ?  
Un clone est une copie exacte à un moment T (un clone fait 15h30 est techniquement différent d'un clone fait à 16h00) d'une autre VM. Elle va fonctionner indépendamment et elle ne sera donc pas lié à ça VM d'origine. On peut la créer très simplement et sert principalement à faire des tests sur la VM parente sans affecter cette dernière.  
Un template est une VM que l'on à bloquer et qui ne peut plus être démarrer et modifié. On ne peut pas l'utiliser en tant que tel, elle ne sert qu'à créer d'autres VMs à mettre en déploiement. Il est aussi possible de créer des fichiers pour personnaliser une VM sur base du template.  
On n'a pas utilisé le système de template car nous ne voulions que nos VM soient indépendante.

## 2. Qu'est-ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit-il?

VMware High-Availability (HA) permet d'éviter qu'une Vm ne se lance pas dans un cluster.
VMware HA va donc Monitorer toutes les VMs et redémarrer automatiquement une VM en cas de problème.

VMware Distributed Resource Scheduler (DRS) permet de bien balancer les ressources dans un cluster. C'est lui qui va choisir sur quelle machine physique notre VM va tourner pour avoir toutes les ressources nécessaires.

Vmotion est la technologie permettant de facilement et rapidement transférer une Vm d'un espace physique à un autre
