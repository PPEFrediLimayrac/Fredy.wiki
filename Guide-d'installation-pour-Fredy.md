Bienvenue sur le projet Fredy réalisé par l'équipe du plot1 de PPE de l'institut Limayrac.

Après avoir récupéré le projet fredy sur votre envireonnement personnel, vous devrez vous assurer d'effectuer les étapes qui vons suivre. Bonne lecture !

Il est impératif que le projet soit dans un **dossier nommé 'Fredy', à la racine du serveur !**
Il s'agit du paramètre par défaut utilisé par l'application. 
Pour le modifier, il vous faut: 
1. aller dans le dossier "includes"
2. ouvrir le fichier "init.php" 
3. modifier la ligne _define('APPLINAME', 'Fredy');_ en changeant la valeur _Fredy_ par le nom du dossier parent de votre projet, ce nom est disponible sur l'image ci-dessous, dans l'encadré bleu.

Une fois votre projet cloné de github, il doit ressembler à cela : 

![dossier parent 'fredy'](http://www.image-heberg.fr/files/1522684854259607136.jpg)

Ensuite, il faut importer le fichier situé dans le dossier BDD nommé "db_fredy.sql" dans votre base données 

![Etapes import Base De Données](http://www.image-heberg.fr/files/15226847731895886697.jpg)

Ouvrez php my admin :
1. cliquer sur 'importer', onglet affecté au _chiffre 1_ sur l'image. 
2. cliquez sur "Choisir un fichier" (_chiffre 2_) 
3. chercher dans le répertoire "./fredy/BDD" le fichier nommé "db_fredy.sql"  (_étape 3_)
4. Enfin, cliquez sur "ouvrir" (_étape 4_) pour voir ce fichier être importé dans votre serveur de données. 

Si la base de données db_fredy est déjà existante, elle sera effacée et recréée, vous n'avez donc pas à la supprimer manuellement ou pas commandes SQL.


Une fois la base de données installée, vous pourrez librement aller sur le site Fredy, en localhost. La page d’accueil est index.php


Vous pourrez créer un utilisateur en accédant à la page de connexion en cliquant sur l'onglet "Connexion" puis "S'inscrire". Vous devez savoir que le mot de passe sera stocké dans la base de données en suivant une procédure de hashage, vous ne pourrez donc pas créer un Demandeur directement dans la base de données.

Vous savez ce qu'il vous faut pour accéder à toutes les pages du site en tant qu'utilisateur. 
Bonne navigation !