- Télécharger les archives suivantes :

-> "DGAC.zip" :

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/document-details?nodeRef=workspace://SpacesStore/c3fc2347-d03b-4f3c-97a7-2721695f9802

-> "[PAY]_Alignement_-_Listes_Non_alignés_(KA).zip" :

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/document-details?nodeRef=workspace://SpacesStore/bf7fc154-b480-4038-9192-cacce893885f

- Décompresser les différentes archives dans votre répertoire local : <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY

Suivre les étapes de décompresser une archive protégée par un mot de passe :
https://github.com/DISIC/sirh-paye-mqd-poc/wiki/WIKI---Trucs-et-astuces

- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

### SUR UN POSTE DE DÉVELOPPEMENT LOCAL

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier Pay :

`cd sirh-paye-data/pay`

3. Déposer les fichiers existants en local sur le serveur SFTP :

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

`put <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/MQD_DONNEES_PAY.txt`

### SUR LA VM DU SERVEUR SFTP

0. Télécharger le fichier des comptes utilisateurs sur la VM depuis ton poste local :

`scp -rf <DESKTOP_PAY_REPOSITORY_LOCATION>/PAY/* root@10.200.54.183:/tmp/PAY/`

1. Se connecter sur la VM :

`ssh root@10.200.54.183`

2. Se connecter sur le serveur distant :

`sftp -P 22 sftpuser-mqdsirh@localhost`

3. Se positionner dans le dossier Pay :

`cd sirh-paye-data/pay`

4. Déposer les fichiers existants en local sur le serveur SFTP :

`put /tmp/PAY/Etat\ Civil.csv`

`put /tmp/PAY/Absence.csv`

`put /tmp/PAY/Adresse.csv`

`put /tmp/PAY/Carriere.csv`

`put /tmp/PAY/Coor\ banc.csv`

`put /tmp/PAY/Enfants.csv`

`put /tmp/PAY/Global.csv`

`put /tmp/PAY/NBI.csv`

`put /tmp/PAY/Position.csv`

`put /tmp/PAY/Temps\ de\ travail.csv`

`put /tmp/PAY/PAY/MQD_DONNEES_PAY.txt`
