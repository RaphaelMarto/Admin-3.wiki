# Désactivation du HA et du DRS  
Comme nous allons connecter nos hyperviseurs ESXI sur du stockage extérieur (le stockage ne se trouvera pas en bare métal) nous allons devoirs désactivé HA et DRS qui servent à optimiser la gestion de stockage en bare métal.
Pour se faire connectez-vous [ici](https://vcenter.ephec-ti.lab/).
Puis choissisez votre cluster -> configurer -> vSphere DRS -> désactiver le
![image](https://user-images.githubusercontent.com/62069633/201921667-2effecce-c6d5-4ce1-ad02-0e3c25312023.png)  
Enfin faite de même pour désactiver HA   
# Création des lun iSCSI
C'est ici que nous allons configurer trueNAS pour ensuite le connecter à nos hyperviseurs ESXI et avoir accès à de l'espace de stockage.
Tout d'abord connectez-vous [ici](https://truenas.ephec-ti.labo)  
Ensuite créer vous votre propre volume de 250GB (pour en laisser aux autres) dans le pool San Students.
Pour se faire aller dans Storage -> Pools -> clique droit sur SAN Students -> add Zvol  
![image](https://user-images.githubusercontent.com/62069633/197806786-fe84ffa9-a358-4a51-9bad-9a8b5c863146.png)
Paramétrer ensuite le nouveau Z volume avec un nom (database-l2.4) et en lui assignant 250 GB
![image](https://user-images.githubusercontent.com/62069633/197813652-41cb1147-e017-40c8-aef0-d6a706b00189.png)  
Maintenant nous allons configurer l'authentification CHAP pour nous donnez un moyen d'accéder à ce volume.  
Allez dans sharing -> Block shares
![image](https://user-images.githubusercontent.com/62069633/197806980-9b597583-04a6-41c1-b797-8686345490ec.png)
Configurer un authorized access  en clicant sur add dans la fenêtre "authorized access"  
![image](https://user-images.githubusercontent.com/62069633/197808213-18b17c18-046b-4e27-91ec-f5422a7e6fec.png)  
Et remplissez les infos demandez (groupe ID = 24, user = user-l24, secret = secret123456).
![image](https://user-images.githubusercontent.com/62069633/197815185-2645b13f-5941-4ed6-8f19-3775dbfd9baf.png)
Ensuite on va créer un target avec l'auth group qu'on viens de créer. Allez donc dans l'onglet "Targets" -> cliquer sur add -> Remplissez le nom et choissisez votre votre groupe dans "Authentifiacton Group Number" le reste peut rester par défault.
![image](https://user-images.githubusercontent.com/62069633/197815923-b19cdd97-fd28-400f-9328-c7a90fbcc29f.png)
Maintenant on va partager notre volume en allant dans l'onglet "extents" -> add et on le configure en lui donnant un nom, en choisissant notre vol dans device et en sélectionnant 1000 rpm dans "lun RPM", pour le reste on laisse comme ça.  
![image](https://user-images.githubusercontent.com/62069633/197817676-78baf281-aae8-4b89-b4b4-d8ceef0d01a4.png)
Enfin on lie le tout ensemble en allant dans l'onglet "Associated Targets" -> add -> on sélectionne tout se qu'on viens de créer  
![image](https://user-images.githubusercontent.com/62069633/197809188-7b095f20-bc01-4fea-a15c-108bffe35c8f.png)
![image](https://user-images.githubusercontent.com/62069633/197817914-1de2cee8-d632-41d3-9c12-e796551672ff.png)  
# Configuration des hôtes
Pour se faire aller dans [vcenter](https://vcenter.ephec-ti.lab) et ajouter un adaptateur à notre VM:  
votre VM -> stockage -> configurer -> Adapteur de stockage -> Ajouter un adapteur ISCSI
![image](https://user-images.githubusercontent.com/62069633/197809843-9921dcc6-2238-4ca5-81f2-439566283c19.png)
Maintenant sélectionner votre nouveau adapteur et modifier l'authentification en "Utiliser le protocole CHAP unidirectionnel" en allant en bas dans l'onglet "Properties". 
![image](https://user-images.githubusercontent.com/62069633/197810266-47bf8d26-84e4-4369-80ac-d2e0cb0c2e4c.png)
Dans l'onglet suivant: "Dynamic discovery" on va lui demander trouver automatiquement les disques en mettant le FQDN du truenas (truenas.san.ephec-ti.labo)
![image](https://user-images.githubusercontent.com/62069633/197810600-936cbae4-7812-43a0-a9c3-726c0537ed15.png)
Vérifier que tout c'est bien passé en vérifiant que les Datatstore commun et privé apparaissent ici
![image](https://user-images.githubusercontent.com/62069633/197811237-705b7ebd-fdde-4364-9716-a311cce351d8.png)
Finalement nous allons créer un data store dans notre cluster pour que nos VMs ai accès à du stockage.
Pour se faire sélectionner votre cluster -> action -> New Datastore  
![image](https://user-images.githubusercontent.com/62069633/201932120-b88ec335-09a8-4b46-ae0c-d325f01ad49d.png)  
Pour la configuration Choisissez juste le type VMFS et mettez votre propre LUN ID.
![image](https://user-images.githubusercontent.com/62069633/201932179-b5e1fec1-42a1-449f-851e-ecb3f9fb70b8.png)  
![image](https://user-images.githubusercontent.com/62069633/201932240-2a098910-f8b2-4274-b3c8-a357e22285ae.png)




