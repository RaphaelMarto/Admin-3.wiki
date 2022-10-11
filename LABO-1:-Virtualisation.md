Wiki créer le 11/10/2022
# Installation ESXI
## Installation de VMware
Pour cela rien de plus simple il suffit de se rendre [ici](https://www.vmware.com/be/products/workstation-player/workstation-player-evaluation.html).
![](https://user-images.githubusercontent.com/62069633/194916238-a7a82d0d-3902-4544-bbc0-a901aa312c60.png)
Et de télécharger VMware.  
Ensuite faite simplement l'installation recommandé.
# Configuration ESXi
## Qu'est ce qu'est ESXi
ESXi est un hyperviseur. Un hyperviseur est un logiciel qui crée et exécute différente machine virtuel (VM). Cela permet ainsi de "créer" plusieurs ordinateurs qui partagent le même matériel.  
Il existe deux type d'hyperviseurs:  
- ### Les hyperviseurs de type 1  
L'hyperviseur natif (ou hyperviseur de type 1) est un hyperviseur qui remplacera l'OS.  
- ### Les hyperviseurs de type 2  
Les hyperviseurs de type 2 sont quand à eux, de simple logiciels tournant sur votre machine (comme VMWare). Ils sont donc plus facile d'installation mais moins performants car ils ne sont pas maître de la machine et doivent se plier aux volontés de l'OS.
## Récupérer l'ISO
Un ISO le fichier image permettant d'installer EXSi. 
Pour récupérer gratuitement l'ISO et obtenir des guides sur l'installation et la configuration de se dernier rendez-vous [ici](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7).  
Ensuit connectez-vous ou créez-vous un compte VMWare.  
![image](https://user-images.githubusercontent.com/62069633/194917721-f53e10c3-afc7-4797-8dd7-6eb3d5d07912.png)
Faite maintenant une demande pour récupérer le produit.  
![image](https://user-images.githubusercontent.com/62069633/194918343-1cd51c01-b8a5-41c2-a72c-7f088cc35c4a.png)
Après avoir compéter le formulaire (si vous y êtes parvenu parce que la technique de se site est douteuse) vous pourrez télécharger l'ISO. 
## Installer EXSi sur VMWare
Maintenant que nous avons notre ISO nous pouvons installer notre hyperviseur de type 2 (EXSi) sur notre hyperviseur de type 1 (VMWare).
Pour se faire cliquer sur "Create a New Virtual Machine" dans le menu qui apparait à l'exécution de VMawre.  

![image](https://user-images.githubusercontent.com/62069633/194924697-557ab932-95d3-49ee-ab0d-9b9fb045d5bd.png) <br>

Choisissez ensuite l'iso de EXSi <br>

![](https://i.goopics.net/9hlexr.png)

Entrez une taille adéquate par exemple 142Go comme conseillé par VMWare.

![](https://i.goopics.net/qbv9pj.png)

Vous pouvez à présent démarrer l'installation de votre machine une fois lancée vous devez appuyer rapidement sur shift+o et entrer la commande suivante: <br>
> runweasel cdromboot systemMediaSize=min

Ceci permet d'éviter qu'une partition nommer VMFSL prenne plus de 32 Go de placer et ne laisse donc pas assez de place pour nos machine futures.
La suite est assez classique:  
- Choisissez la un disque où installer EXSi (ici la partition précédemment défini)  
- Choisissez un type de clavier  
- Choisissez un mot de passe pour l'utilisateur root (admin)  
# Installations des VM CentOS 7  
Community Enterprise Operating System (ou CentOS) est une distribution Linux qui, comme son nom l'indique, est plutôt destiné aux entreprises. Ainsi ces plus grandes qualités sont:  
- Une grande sécurité  
- Une grande stabilité  
- De longue périodes entre les différentes versions (se qui est effectivement un avantage car on doit moins souvent mettre à jour)  

Cependant ces avantages viennent avec un inconvénient: il y a moins de logiciel compatible avec CentOS

Deux versions de CentOS existe:  
- CentOS Linux qui est basé sur le code source de la distribution payante Red Hat Enterprise Linux (la version gratuite en quelque sorte)  
- CentOS Stream qui est "la version futur de Red Hat Enterprise Linux" dans lequel les gens peuvent collaboré pour faire évoluer RHEL et donc CentOS Linux.

1. Tout d'abord récupérez un iso centOS 7 [ici](https://www.centos.org/download/) (ne regardez que CentOS Linux pas CentOS Stream).

![](https://i.goopics.net/0tlh72.png)

2. Lancez la machine EXSi installé auparavant puis entrez l'adresse donnée a l'écran.

![](https://i.goopics.net/j589h8.png)

3. Une fois arriver à cet écran connectez vous avec l'utilisateur root créé précédemment.

![](https://i.goopics.net/uuqmbc.png)

4. Quand vous serez connecté, cliquez sur "Créer/enregistrer une machine virtuelle".

![](https://i.goopics.net/thvvq3.png)

5. Sélectionner crée une nouvelle machine puis sélectionner votre distribution.

![](https://i.goopics.net/byooo2.png)

6. Choisissez bien banque de données et sélectionner l'iso centOS.

![](https://i.goopics.net/7j3mev.png)

7. Une fois cela fait, cliquez sur "terminer" et lancer la machine ce qui vous emmènera à cet écran.

![](https://i.goopics.net/jmcm0n.png)

8. Résolvez tous les problèmes en commencent par activer le réseaux (mettre on)

![](https://i.goopics.net/o8qxdo.png)

9. Vérifiez bien que le disk est bien sélectionné.

![](https://i.goopics.net/6i0mm6.png)

10. Ajoutez le lien vers le miroir utilisé.

![](https://i.goopics.net/1ck3ti.png)

11. Pour le dernier vous devez choisir votre mode d'installation adéquat.

![](https://i.goopics.net/2bunvj.png)

12. Puis vous pouvez lancer l'installation pendant que celle-ci s'effectue vous pouvez déjà créé un utilisateur et mettre le mot de passe root

![](https://i.goopics.net/alm9pk.png)

13. Recommencez tout pour créer le service Web et activer se dernier grâce à la commande `systemctl start httpd`.
# Configuration du vswitch

1. Cliquez sur ajouter "un groupe de ports" dans le menu "Mise en réseau".

![](https://i.goopics.net/eskwuq.png)

2. Entrez le nom (Vlan 10) et l'ID (10) du Vlan en utilisant vSwitch0.  

![](https://i.goopics.net/bay0fa.png)  

3. Recommencez pour créez le deuxième Vlan (le 20).   
4. Allez éditer vos machine CentOS créé précédemment et changer leur réseau sur ceux que vous venez de créer (10 pour le client et 20 pour le server).

![](https://i.goopics.net/2gri55.png)

5. Pour vérifier que Vos VM ont bien été attribué, allez dans le menu de vos réseaux et vérifiez qu'il y ai bien un 1 dans la colonne VM.

![](https://i.goopics.net/etn71p.png)

# Configuration du routeur
Recréez une VM comme montrer précédemment.  
Maintenant allez dans `/etc/sysctl.conf`  
Et ajoutez `net.ipv4.ip_forward = 1` qui permet d'activer le routage.  
Entrez maintenant la commande `sysctl -p /etc/sysctl.conf`.  
Enfin redémarrer le service network avec `service network restart`  

Maintenant connectez la machine dans les deux Vlan déjà créez comme vu précédemment.  
## Configurations pour pouvoir atteindre le serveur web.
1. Sur nos machines entrez la commande `nmtui`.


![image](https://user-images.githubusercontent.com/62069633/194961121-630c7889-f66f-4b5d-8536-15d8af81d82c.png)

2. Entrez sur enter et choisissez l'interface réseau "ens192" pour l'éditer.  

![image](https://user-images.githubusercontent.com/62069633/194961327-04a0f670-b312-4c7b-9c78-6c59e0107617.png)

3. Ici dans "Manuel" entrez les adresses IP ainsi que la passerelle (l'IP mise sur le router)

![](https://i.goopics.net/yhfwpv.png)

L'IP de notre client se trouvant sur le VLAN 10 serra 192.168.10.1 et sa passerelle: 192.168.10.254.  
L'IP de notre serveur se trouvant sur le VLAN 20 serra 192.168.20.1 et sa passerelle: 192.168.20.254.  

4. Maintenant on va configurer les IP du router:

![image](https://i.goopics.net/5ngar8.png)

Sur "ens192" on lui configurera l'IP 192.168.0.1.  
Sur "Wired connection 1" qui est le VLAN 10 on lui configurera l'IP 192.168.10.254.  
Sur "Wired connection 2" qui est le VLAN 20 on lui configurera l'IP 192.168.20.254.  

5. Enfin on va désactiver sur toute nos machines leur firewall pour ouvrir tout les ports grâce aux commandes:  
`systemctl disable firewalld` et `systemctl stop firewalld`.  
on pourra les remettres plus tard après avoir analyser les ports que nous utilisons et en les whitelistant.
