# Connexion au Vcenter
Par le biais de OpenVPN nous allons établir une connexion avec http://vcenter.ephec-ti.lab <br>
Entrée vos identifiant pour arriver sur le tableau de bord.<br>
![image](https://user-images.githubusercontent.com/92374387/197590740-ec011fde-366d-49e4-babe-2d9b678ff0ba.png)

# Créations des nouvelles machines
- Tout d'abord faite clique droit sur l'infra puis cliquer sur nouvelle machine virtuelle.<br>
![image](https://user-images.githubusercontent.com/92374387/197591003-503f3061-36a7-4012-914c-aa3b3adf9e8d.png)<br>

- Ensuite sélectionner créer une nouvelle machine puis donner lui un nom 

- Sélectionner le dossier et l'infra correspondent (ici student et infra-stu)

- Choissiser l'emplacement du stockage (ici vsanDatastore) <br>
![image](https://user-images.githubusercontent.com/92374387/197592156-c4acc8b5-4aeb-4803-8b5b-d12d053a429a.png)

- Sélectionner la version compatible avec la version la plus récent de ESX.

- Mais ici au lieu de faire une VM nous allons remettre une couche ESX donc sélectionner les option comme ci-dessous.<br>
![image](https://user-images.githubusercontent.com/92374387/197592787-082bb2f4-d196-43f5-994d-4c491f8622f4.png)

- Finalement allouer la puissance nécessaire (CPU, RAM,...) et choisisse votre image ISO (Qui dans notre cas ce trouve dans vsanDatastore)<br>
![image](https://user-images.githubusercontent.com/92374387/197593302-b1018171-b41c-4da6-a797-b8deee4d24a9.png)


# Paramétrages des nouvelles machines

- Une fois la machine installer et lancer rentrée dans les paramettre en appuyant sur F2

- Puis allez dans network management

- Finalement changer l'adresse ip , masque ip et la gateway par défaut <br>

![image](https://user-images.githubusercontent.com/92374387/197595074-c481a865-25e1-4b14-9336-260e3e36efda.png)


# Création du nouveau cluster

- Clique droit sur DC-Student <br>

![image](https://user-images.githubusercontent.com/92374387/197595295-c3265350-2970-4aa8-a795-1f7168b23e84.png) 

- Puis cliquer sur crée un nouveau cluster

- Donner lui un Nom et activer DRS et HA

- Enfin ajouter vos 2 machine au cluster, en fessant clique droit sur votre cluster puis en remplissant les info nécessaire <br>

![image](https://user-images.githubusercontent.com/92374387/197595724-4a117bd4-adee-48fe-a3bc-876d2114adb9.png)


# Questions
## 1. Quelle est la différence entre le clone de machines et les templates dans vcenter? Pourquoi les templates n'ont pas été utilisé dans ce cas?  
Un clone est une copie exacte d'une autre VM qui va fonctionner indépendamment. Elle ne serra donc pas lié à ça VM d'origine.
Un template est une image d'une VM. On ne peut pas l'utiliser en tant que tel, elle ne sert qu'a créer d'autres VM.
## 2. Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit il?


