# Intro

Dans cette documentation nous allons voir l'installation de LibreNMS par Docker et la configuration d'une alarme.  
LibreNMS est une application de surveillance de réseau open source qui vous permet de surveiller et de gérer votre infrastructure de réseau de manière efficace. En utilisant Docker, vous pouvez facilement déployer LibreNMS sur votre serveur Linux sans avoir à installer les dépendances du logiciel directement sur votre système.

Dans cette documentation, nous vous guiderons pas à pas dans le processus d'installation de LibreNMS avec Docker et la configuration d'une alarme qui se déclenchera lorsque la mémoire vive d'un dispositif spécifique dépasse un seuil défini.

# Prérequis
Avoir un server linux à disposition sur le réseau à surveiller.

# Docker et docker compose 
## Docker

Docker est un logiciel de virtualisation léger qui permet de créer et de déployer des applications dans des conteneurs isolés, qui regroupent tous les fichiers nécessaires à l'exécution d'une application et qui sont isolés des autres processus et ressources du système. En utilisant Docker, vous pouvez découpler les applications des infrastructures sur lesquelles elles s'exécutent, ce qui rend le déploiement et la gestion des applications plus facile et plus rapide. Docker est largement utilisé dans les entreprises et les projets open source pour déployer et gérer des applications de manière rapide et flexible.  
### Installation
Sur votre server linux installer tout d'abord les différentes dépendances nécessaire:  
`sudo apt install apt-transport-https ca-certificates curl software-properties-common`  
Maintenant ajouter la clé GPG:  
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
<details>
<summary>Qu'est ce qu'une clé GPG?</summary>

Une clé GPG (GNU Privacy Guard) est une paire de clés publique et privée utilisée pour signer et chiffrer des données. Ici elle utiliser pour s'assurer que nous avons bien la version officiel de docker.

</details> 

Ajouter le repo Docker:  
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`  
`apt-cache policy docker-ce`  
Installer Docker:  
`sudo apt install docker-ce`  

## Docker Compose
Docker Compose est un outil de ligne de commande qui permet de définir et de gérer des applications Docker composées de plusieurs conteneurs. Il utilise un fichier de configuration YAML pour décrire l'application et ses dépendances, et offre une interface simple pour démarrer, arrêter et supprimer l'application. Docker Compose est particulièrement utile pour les applications qui nécessitent plusieurs conteneurs pour fonctionner et qui peuvent être difficiles à déployer et à gérer sans outil de gestion.  

### Installation
Télécharger docker compose 1.26:    
`sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`  
Accorder la permition d'exécution à docker compose:  
`sudo chmod +x /usr/local/bin/docker-compose`

# LibreNMS
LibreNMS est une application de surveillance de réseau open source qui vous permet de surveiller et de gérer votre infrastructure de réseau de manière efficace. Elle utilise des protocoles de communication tels que SNMP, ICMP, et HTTP pour récupérer des données de performance et de disponibilité de vos dispositifs de réseau, et fournit une interface Web pour afficher ces données de manière claire et organisée. LibreNMS prend en charge une large gamme de dispositifs de réseau, tels que des routeurs, des switches et des serveurs, et vous permet de configurer des alertes pour être averti en cas de problème ou de défaillance de l'un de vos dispositifs. En utilisant LibreNMS, vous pouvez maintenir un réseau fiable et disponible en tout temps.  

## Installation et lancement
Tout d'abord récupérer le zip contenant le docker de libreNMS:  
`wget https://github.com/librenms/docker/archive/refs/heads/master.zip`
Maintenant installer unzip qui vous permettra et dézipper le zip:  
`apt-get install unzip`  
`unzip master.zip`
Rendez-vous dans où se trouve le docker-compose:  
`cd docker-master/examples/compose`  
Enfin lancer le docker-compose:  
`docker-compose up -d`

## configuration d'une alarme dans libreNMS  
### Accéder à libreNMS
Pour accéder à l'application ouvrer votre navigateur et tapper l'IP de votre serveur ubuntu avec le port 8000 (par ex: 10.128.3.142:8000).  
Si c'est la première fois que vous vous connectez vous devrez créer un compte sinon connecter vous.
### Ajouter un appareil à surveiller
Maintenant il faut ajouter l'appareil que vous souhaiter surveillé, pour se faire aller dans "Devices" -> "Add Device".
Ajouter ensuite simplement l'IP de l'appareil que vous souhaiter monitorer dans "Hostname or IP" et cliquer sur "Add device".  
Un message devrait ensuite apparaitre pour vous confirmer que tout c'est bien passé.

<details>
<summary>Photos :</summary>

![image](https://user-images.githubusercontent.com/62069633/209834457-6e22e8f0-2f15-4b89-8161-bd5c78726162.png)
![image](https://user-images.githubusercontent.com/62069633/209844616-6dcbbb49-a3b3-42d5-9a11-b1dcbed96e78.png)

</details> 


![image](https://user-images.githubusercontent.com/62069633/209835180-246f899f-1cd5-4859-9047-8c7dcd54871b.png)
![image](https://user-images.githubusercontent.com/62069633/209835721-87aa6434-2a2c-496d-8579-666ab209dd92.png)
![image](https://user-images.githubusercontent.com/62069633/209837511-9316d72f-66af-4a0a-886a-c6918539d56b.png)
