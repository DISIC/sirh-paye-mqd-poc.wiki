- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier CALENDRIER :

`cd sirh-paye-data/calendrier`

3. Télécharger le fichier existant en local :

`put <DESKTOP_CALENDRIER_REPOSITORY_LOCATION>/Calendrier\ de\ Gestion/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ DGAC\ -\ Sous-direction\ x\ -\ v0.2.csv`

`put <DESKTOP_CALENDRIER_REPOSITORY_LOCATION>/Calendrier\ de\ Gestion/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ MSO\ -\ Sous-direction\ x\ -\ v0.1.csv`
