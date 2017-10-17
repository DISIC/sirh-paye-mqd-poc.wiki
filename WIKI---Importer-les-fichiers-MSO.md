- Télécharger l'archive : "[PAY]_Alignement_-_Listes_Non_alignés_(KA).zip" :

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/document-details?nodeRef=workspace://SpacesStore/bf7fc154-b480-4038-9192-cacce893885f

- Décompresser l'archive dans votre répertoire local : <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO

- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

### SUR UN POSTE DE DÉVELOPPEMENT LOCAL

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier MSO :

`cd sirh-paye-data/mso`

3. Télécharger les fichiers existants en local issus de l'archive "[PAY]_Alignement_-_Listes_Non_alignés_(KA).zip" :

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Etat\ Civil.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Absence.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Adresse.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Carriere.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Coor\ banc.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Enfants.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Global.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/NBI.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Position.csv`

`put <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/Temps\ de\ travail.csv`

### SUR LA VM DU SERVEUR SFTP

0. Télécharger les fichiers sur la VM depuis ton poste local :

`scp -rf <DESKTOP_MSO_REPOSITORY_LOCATION>/MSO/* root@10.200.54.183:/tmp/MSO/`

1. Se connecter sur la VM :

`ssh login@10.200.xx.yyy`

2. Se connecter sur le serveur distant :

`sftp -P 22 sftpuser-mqdsirh@localhost`

3. Se positionner dans le dossier MSO :

`cd sirh-paye-data/mso`

4. Déposer les fichiers existants en local sur le serveur SFTP :

`put /tmp/MSO/Etat\ Civil.csv`

`put /tmp/MSO/Absence.csv`

`put /tmp/MSO/Adresse.csv`

`put /tmp/MSO/Carriere.csv`

`put /tmp/MSO/Coor\ banc.csv`

`put /tmp/MSO/Enfants.csv`

`put /tmp/MSO/Global.csv`

`put /tmp/MSO/NBI.csv`

`put /tmp/MSO/Position.csv`

`put /tmp/MSO/Temps\ de\ travail.csv`