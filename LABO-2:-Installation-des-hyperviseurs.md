# Connexion au Vcenter
# Créations des nouvelles machines
# Paramétrages des nouvelles machines
# Création du nouveau cluster
# Questions
## 1. Quelle est la différence entre le clone de machines et les templates dans vcenter? Pourquoi les templates n'ont pas été utilisé dans ce cas?  
Un clone est une copie exacte d'une autre VM qui va fonctionner indépendamment. Elle ne serra donc pas lié à ça VM d'origine.
Un template est une image d'une VM. On ne peut pas l'utiliser en tant que tel, elle ne sert qu'a créer d'autres VM.
## 2. Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit il?


