# Intro

Dans cette documentation nous allons voir l'installation de LibreNMS par Docker et la configuration d'une alarme.  
LibreNMS est une application de surveillance de réseau open source qui vous permet de surveiller et de gérer votre infrastructure de réseau de manière efficace. En utilisant Docker, vous pouvez facilement déployer LibreNMS sur votre serveur Linux sans avoir à installer les dépendances du logiciel directement sur votre système.

Dans cette documentation, nous vous guiderons pas à pas dans le processus d'installation de LibreNMS avec Docker et la configuration d'une alarme qui se déclenchera lorsque la mémoire vive d'un dispositif spécifique dépasse un seuil défini.

# Prérequis
Avoir un serveur Linux à disposition sur le réseau a surveillé.

## Installation de SNMP

Tout d’abord récupérer le paquet SNMP en entrant la commande suivante (valable pour Ubuntu/Debian).

`apt install snmpd`

Une fois installer il faut aller dans le fichier snmpd.conf.

`sudo nano /etc/snmp/snmpd.conf`

Dans le fichier vous pouvez changer les informations de contact et d’emplacement.

Puis changer agentsaddress pour écouter sur le localhost ainsi qu’une interface IP.

`agentAddress udp:127.0.0.1:161,udp:10.128.3.142:161`

Enfin modifier la community avec les informations nécessaires.

`rocommunity NomCommunity IP/Hostname OID/View`

Une fois les modifications terminé sauvegarder et relancer le service snmpd.

`sudo systemctl restart snmpd.service`

Pour pouvoir récupérer des informations sur un autre hôte il faut utiliser snmpwalk ou snmpget.

`snmpwalk -v 2c -c public 10.0.0.201`

-v pour la version -c pour le nom de la community

# Docker et docker compose 
## Docker

Docker est un logiciel de virtualisation léger qui permet de créer et de déployer des applications dans des conteneurs isolés, qui regroupent tous les fichiers nécessaires à l'exécution d'une application et qui sont isolés des autres processus et ressources du système. En utilisant Docker, vous pouvez découpler les applications des infrastructures sur lesquelles elles s'exécutent, ce qui rend le déploiement et la gestion des applications plus facile et plus rapide. Docker est largement utilisé dans les entreprises et les projets open source pour déployer et gérer des applications de manière rapide et flexible.  
### Installation
Sur votre serveur Linux installer tout d'abord les différentes dépendances nécessaires:  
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
Maintenant installer unzip qui vous permettra de dézipper le zip:  
`apt-get install unzip`  
`unzip master.zip`  
Rendez-vous dans le dossier où se trouve le docker-compose:  
`cd docker-master/examples/compose`  
Enfin lancer le docker-compose:  
`docker-compose up -d`

## configuration d'une alarme dans libreNMS  
### Accéder à libreNMS
Pour accéder à l'application ouvrer votre navigateur et tapper l'IP de votre serveur Ubuntu avec le port 8000 (par ex: 10.128.3.142:8000).  
Si c'est la première fois que vous vous connectez vous devrez créer un compte sinon connectez-vous.
### Ajouter un appareil à surveiller
Maintenant il faut ajouter l'appareil que vous souhaiter surveillé, pour se faire aller dans "Devices" -> "Add Device".
Ajouter ensuite simplement l'IP de l'appareil que vous souhaiter monitorer dans "Hostname or IP" et cliquer sur "Add device".  
Un message devrait ensuite apparaitre pour vous confirmer que tout s'est bien passé.

<details>
<summary>Photos :</summary>

![image](https://user-images.githubusercontent.com/62069633/209834457-6e22e8f0-2f15-4b89-8161-bd5c78726162.png)
![image](https://user-images.githubusercontent.com/62069633/209844616-6dcbbb49-a3b3-42d5-9a11-b1dcbed96e78.png)

</details> 

### Ajouter une alerte

Pour ajouter une alerte aller dans le menu "Alerts" -> "Alerts Rules" et cliquer ensuite sur "Create new alert rule".  
Donner ensuite un nom à votre alert dans "Rule name" choisissez les règles pour le déclenchement de l'alerte, par exemple: "mempools.mempool_perc" "greater or equal" "60" pour: Lorsque le pourcentage d'utilisation de la mémoire est plus grand ou égal à 60.  
Choisissez ensuite le "Delay" qui indique combien de temps la règle doit être vrai avant que l'alerte ne soit envoyée.  
Enfin dans "Match devices,.." sélectionner l'appareil précédemment monitorer.
<details>
<summary>Photos :</summary>

![image](https://user-images.githubusercontent.com/62069633/209835721-87aa6434-2a2c-496d-8579-666ab209dd92.png)
![image](https://user-images.githubusercontent.com/62069633/209837511-9316d72f-66af-4a0a-886a-c6918539d56b.png)

</details> 


# Synthèse

## OID et MIB
La MIB (Management Information Base) est un concept utilisé dans la gestion de réseaux informatiques pour stocker et accéder à des informations sur les éléments gérés du réseau.
La MIB est une table qui se trouve sur nos machines et qui est organisée de manière hiérarchique. <br>Chaque niveau peut avoir une ou plusieurs case avec un numéro et une information lié à celle-ci.

C’est avec la MIB que nous allons pouvoir construit nos OID (object identifier) qui nous permettent donc de lier cette suite de chiffres (OID) et de la traduire en information intelligible pour l’informaticien.
### MIB:<br>
![image](https://user-images.githubusercontent.com/92374387/209845455-26e5565d-9df6-4667-8869-4c3e07f54508.png)<br>

Ex : 1.3.6.1.4.1.343<br>
   1 ISO<br>
   1.3 organization,<br>
   1.3.6 DoD,<br>
   1.3.6.1 internet,<br>
   1.3.6.1.4 private,<br>
   1.3.6.1.4.1 IANA enterprise numbers,<br>
   1.3.6.1.4.1.343 Intel Corporation<br>

## Authentification et community

Un community dans MIB est une chaîne de caractères qui sert de mot de passe pour accéder à des informations contenues dans la MIB, il est utilisé pour limiter l'accès à des informations sensibles dans la MIB et pour autoriser uniquement certains gestionnaires de réseau à accéder à ces informations.

Le SNMP utilise des communities pour autoriser l'accès à la MIB. Lorsqu'un gestionnaire de réseau envoie une requête SNMP à un agent de gestion, il doit spécifier le community à utiliser pour accéder à la MIB. Si le community spécifié correspond à un community autorisé sur l'agent de gestion, la requête est autorisée et les informations demandées sont renvoyées au gestionnaire de réseau. Si le community spécifié ne correspond pas à un community autorisé, la requête est rejetée et aucune information n'est renvoyée.  

Chaque appareil a ça propre community qui de base s’appelle public pour mettre en place votre community il suffit d’écrire rocommunity pour le read-only ou rwcommunity pour read and write.<br>
Ensuite le nom de votre community (default=public) puis la source qui peut donc être une adresse IP ou un hostname ou default ensuite à la fin vous pouvez ajouter l’OID c’est optionnel et seulement disponible en version 2c.<br>
Ex :  rocommunity public 192.168.0.1

La v3 n’utilise pas les community.

La v1 et v2 utilisent ces community pour s’identifier et communiquer entre appareils.

## Les apport de SNMPv3

Les apports de SNMPv3 sont la sécurité qui est presque inexistante dans le V1 et V2.<br>
La sécurité mise en place dans la v3 est:
- L’authentification pour s’assurer de la personne avec qui on communique
- le chiffrement pour éviter que nos informations ne fuite
- l’estampillage du temps pour éviter le replay de nos paquets 
- le view access control model qui nous permet de choisir qui peut lire ou écrire dans la MIB.

## SNMP Traps

Les traps sont des alertes envoyer pour prévenir d’un problème.<br> Ces informations circulent sur le port 162 en UDP.<br> Les traps sont prédéfinies dans la MIB, pour qu'ils soient pris en compte il faut qu'ils soient compris dans la MIB aussi non ils seront ignorés.

# Sources

Pcwld, "What is SNMP? Basic Tutorial on NMS, MIBs, OIDs, Traps & Agents", consulter le 28/12/22, https://www.pcwdld.com/what-is-snmp-and-tutorial#wbounce-modal <br> Wikipédia, "Management information base", consulter le 28/12/22, https://fr.wikipedia.org/wiki/Management_information_base
<br>
Frameip, "PROTOCOLE SNMP", consulter le 28/12/22, <br>
https://www.frameip.com/snmp/?video=196#1-8211introduction-au-protocole-snmp <br>
