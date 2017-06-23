- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier User :

`cd sirh-paye-data/user`

3. Télécharger le fichier existant dans le code source :

`put <DESKTOP_SOURCE_CODE_REPOSITORY_LOCATION>/mqd-root-project/supplier/config/template/livraison/Utilisateurs.csv`
