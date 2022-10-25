1) Créer un Z volume sur le pool
![image](https://user-images.githubusercontent.com/62069633/197806786-fe84ffa9-a358-4a51-9bad-9a8b5c863146.png)
2) Paramétrer le nouveau Z volume avec un nom (database-l2.4) et lui assigner 250 GB
![image](https://user-images.githubusercontent.com/62069633/197813652-41cb1147-e017-40c8-aef0-d6a706b00189.png)
3) Dans sharing -> Block shares
![image](https://user-images.githubusercontent.com/62069633/197806980-9b597583-04a6-41c1-b797-8686345490ec.png)
Configurer un authorized access (groupe ID = 24, user = user-l24, secret = secret123456)
![image](https://user-images.githubusercontent.com/62069633/197808213-18b17c18-046b-4e27-91ec-f5422a7e6fec.png)
5) Créer un target entre un portail (address ip et port) un group, une méthode d'auth (chap) et l'auth group qu'on vien de créer
![image](https://user-images.githubusercontent.com/62069633/197808680-a104fc2a-4020-4284-af81-9478ac07c31d.png)
6) claim le disque (lun 1000 rpm et le reste défault)
![image](https://user-images.githubusercontent.com/62069633/197808826-abbc0b7c-0f73-42d2-a1ff-f90a5ef69d6d.png)
7) lié le tout ensemble
![image](https://user-images.githubusercontent.com/62069633/197809188-7b095f20-bc01-4fea-a15c-108bffe35c8f.png)
![image](https://user-images.githubusercontent.com/62069633/197809260-d0724b5a-4a43-4313-9f55-2710771b5f8d.png)
8) aller dans vcenter et ajouter un adaptateur à notre VM
![image](https://user-images.githubusercontent.com/62069633/197809843-9921dcc6-2238-4ca5-81f2-439566283c19.png)
9) modifier l'auth
![image](https://user-images.githubusercontent.com/62069633/197810266-47bf8d26-84e4-4369-80ac-d2e0cb0c2e4c.png)
10) trouver automatiquement les disques en mettant le lien truenas
![image](https://user-images.githubusercontent.com/62069633/197810600-936cbae4-7812-43a0-a9c3-726c0537ed15.png)
11) Vérifier que tout c'est bien passé en vérifiant que les Datatstore commun et privé apparaissent ici
![image](https://user-images.githubusercontent.com/62069633/197811237-705b7ebd-fdde-4364-9716-a311cce351d8.png)
12) Créer un data store dans le le cluster
![image](https://user-images.githubusercontent.com/62069633/197811586-33301ec5-9d38-4aed-b9d9-e751204cb363.png)



