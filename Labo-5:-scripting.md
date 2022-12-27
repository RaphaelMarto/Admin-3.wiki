#Introduction
Les scripts PowerShell suivant permettent de gérer les comptes utilisateurs dans Active Directory à partir de fichiers CSV. Ils sont conçus pour être exécutés sur un serveur Windows servant d'AD. 
Pour savoir comment installer un AD rendez-vous [ici](https://github.com/RaphaelMarto/Admin-3/wiki/Labo-4:-Installation-et-param%C3%A9trage-d'un-active-directory).  
Chaque script utilise un csv dédier qui doivent se trouver au même endroit que le script.

# Les scripts
## Créer des comptes utilisateurs à partir d'un fichier CSV
Ce script permet de créer de nouveaux comptes utilisateurs dans Active Directory à partir d'un fichier CSV nommé "add.csv". Le fichier CSV doit avoir la structure suivante, avec une colonne pour le nom, le prénom et le nom de compte de chaque utilisateur, ainsi que pour le mot de passe :

```
"first_name","last_name","username","password"
"John","Doe","jdoe","P@ssw0rd"
```

Le script parcourt chaque ligne du fichier CSV et crée un nouveau compte utilisateur en utilisant les informations spécifiées. Si le compte existe déjà, un message d'erreur est affiché.

```
Import-Module ActiveDirectory


$users = Import-Csv -Path 'add.csv' -Header "first_name", "last_name", "username", "password"
foreach ($user in $users) {
    $last_name = $user.last_name
    $first_name = $user.first_name
    $full_name = "$first_name $last_name"
    $username = $user.username
    $password = $user.password

    if (Get-ADUser -Filter {SamAccountName -eq $username}) {
        Write-Host "Il existe deja  un utilisateur $username"
    }
    else {
        $ou = 'ou=Utilisateurs,dc=L2-4,dc=lab'
        New-ADUser -Name $full_name -SamAccountName $username -GivenName $first_name -Surname $last_name -DisplayName $full_name -Path $ou -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force)
        Write-Host "$username a  bien ete creer"
    }
}
```

## Désactiver des comptes utilisateurs à partir d'un fichier CSV
Ce script permet de désactiver des comptes utilisateurs dans Active Directory à partir d'un fichier CSV nommé "disable.csv". Le fichier CSV doit avoir la structure suivante, avec une seule colonne pour le nom de compte de chaque utilisateur :  
```
"username"
"jdoe"
```

Le script parcourt chaque ligne du fichier CSV et crée un nouveau compte utilisateur en utilisant les informations spécifiées. Si le compte existe déjà, un message d'erreur est affiché.

```
Import-Module ActiveDirectory

$users = Import-Csv -Path 'disable.csv' -Header "username"
foreach ($user in $users) {
    $username = $user.username

    if (Get-ADUser -Filter {SamAccountName -eq $username}) {
        try {
            Disable-ADAccount -Identity (Get-ADUser -Filter {SamAccountName -eq $username})
            Write-Host "$username à bien ete desactive"
        }
        catch {
            Write-Host "Une erreur s'est produite lors de la desactivation de $username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $username"
    }
}
```

## Débloquer des comptes utilisateurs à partir d'un fichier CSV

Ce script permet de débloquer des comptes utilisateurs dans Active Directory qui ont dépassé le nombre de tentatives de login erroné à partir d'un fichier CSV nommé "unlock.csv". Le fichier CSV doit avoir la structure suivante, avec une seule colonne pour le nom de compte de chaque utilisateur :  
```
"username"
"jdoe"
```  
Le script parcourt chaque ligne du fichier CSV et débloque le compte de l'utilisateur en utilisant le nom de compte spécifié. Si le compte n'existe pas ou si une erreur se produit lors du déblocage du compte, un message d'erreur est affiché.
```
Import-Module ActiveDirectory

$users = Import-Csv -Path 'unlock.csv' -Header "username"
foreach ($user in $users) {
    $username = $user.username

    if (Get-ADUser -Filter {SamAccountName -eq $username}) {
        try {
            Unlock-ADAccount -Identity (Get-ADUser -Filter {SamAccountName -eq $username})
            Write-Host "$username a bien ete debloque"
        }
        catch {
            Write-Host "Une erreur s'est produite lors du deblocage de $username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $username"
    }
}
```

## Modifier le nom, le prénom ou le nom de compte d'un utilisateur à partir d'un fichier CSV  

Ce script permet de modifier le nom, le prénom ou le nom de compte d'un utilisateur dans Active Directory à partir d'un fichier CSV nommé "modify.csv". Le fichier CSV doit avoir la structure suivante, avec une colonne pour le nom, le prénom et le nom de compte de chaque utilisateur, ainsi que pour le nouveau nom, le nouveau prénom et le nouveau nom de compte :  
```
first_name,last_name,username,new_first_name,new_last_name,new_username
John,Doe,jdoe,Johnny,Doe,johnny.doe
```
Le script parcourt chaque ligne du fichier CSV et modifie le nom, le prénom et le nom de compte de l'utilisateur en utilisant les nouvelles valeurs spécifiées. Si le compte n'existe pas ou si une erreur se produit lors de la modification du compte, un message d'erreur est affiché.  

```
Import-Module ActiveDirectory

$users = Import-Csv -Path 'modify.csv' -Header "username", "new_first_name", "new_last_name", "new_username"
foreach ($user in $users) {
    $username = $user.username
    $new_first_name = $user.new_first_name
    $new_last_name = $user.new_last_name
    $new_username = $user.new_username

    if (Get-ADUser -Filter {SamAccountName -eq $username}) {
        try {
            # Modifiez le prénom, le nom et le nom de compte de l'utilisateur
            Set-ADUser -Identity (Get-ADUser -Filter {SamAccountName -eq $username}) -GivenName $new_first_name -Surname $new_last_name -SamAccountName $new_username
            Write-Host "$username a bien ete modifie"
        }
        catch {
            Write-Host "Une erreur s'est produite lors de la modification de $username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $username"
    }
}
```
# Automatisé l'exécution des scripts

Pour automatiser l'exécution d'un de ces scripts toutes les heures il faut utiliser la fonction de planification de tâches de Windows. 
Faites windows et tapez "Task Scheduler".  
Dans l'application allez dans "action" -> "Create Task...".  
![image](https://user-images.githubusercontent.com/62069633/209705516-cfc61f49-c2f4-4ffc-8517-c95cb43e7b20.png)

Dans le menu "General" donnez un nom à la tâche et cochez la case "run whether user is logged on or not".  
Dans le menu "Triggers" cliquez sur "New..." et cochez la case "Repeate task every" choisissez ensuite "1 hour" et "indefinitely" pour plus de sécurité vous pouvez aussi cochez la case "stop task if...".   
Dans le menu "Actions" cliquez sur "New..." et sélectionnezr le chemin où se trouve le script et le csv.  
Cliquez sur "OK" pour finaliser la création de la case.  


<details>
<summary>Photos : </summary>

![image](https://user-images.githubusercontent.com/62069633/209705617-cb952a03-a684-4e07-9ce8-cc0680c84654.png)
![image](https://user-images.githubusercontent.com/62069633/209705688-03a9bd3e-babe-4c65-a14e-958c80a1c90f.png)
![image](https://user-images.githubusercontent.com/62069633/209705913-b69aab67-c884-47ec-9d3f-0bfb2bb6adb6.png)
![image](https://user-images.githubusercontent.com/62069633/209706035-d0bf1d68-21c6-4306-bdf2-7d4010f7b14c.png)
![image](https://user-images.githubusercontent.com/62069633/209706169-f0ae1fbb-6040-4320-a728-5c312a20a22e.png)

</details> 

Vous pouvez voir si votre tâche à bien été ajouter en regardant l'onglet "Active Tasks"
![image](https://user-images.githubusercontent.com/62069633/209706704-e45583a7-7257-4e62-bf1d-fb4b6b92f0e5.png)






