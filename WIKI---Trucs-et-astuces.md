- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier Pay :

`cd sirh-paye-data/pay`

3. Télécharger les fichiers existants en local issus de l'archive "[PAY]_Alignement_-_Listes_Non_alignés_(KA).zip" :

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Etat\ Civil.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Absence.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Adresse.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Carriere.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Coor\ banc.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Enfants.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Global.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/NBI.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Position.csv`

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/Temps\ de\ travail.csv`

4. Se positionner dans le dossier User :

`cd ../user`

5. Télécharger le fichier existant dans le code source :

`put <DESKTOP_SOURCE_CODE_REPOSITORY_LOCATION>/mqd-root-project/supplier/config/template/livraison/Utilisateurs.csv`

- Décompresser une archive protégée par un mot de passe (e.g. DGAC) :

`7z x <ARCHIVE_NAME>.zip -aoa -o<TARGET_LOCAL_DIRECTORY> -p <ARCHIVE_PASSWORD>`