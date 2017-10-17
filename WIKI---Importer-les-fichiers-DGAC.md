- Télécharger l'archive "DGAC.zip" :

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/document-details?nodeRef=workspace://SpacesStore/c3fc2347-d03b-4f3c-97a7-2721695f9802

- Décompresser l'archive dans votre répertoire local : <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC

Suivre les étapes de décompresser une archive protégée par un mot de passe :
https://github.com/DISIC/sirh-paye-mqd-poc/wiki/WIKI---Trucs-et-astuces

- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

### SUR UN POSTE DE DÉVELOPPEMENT LOCAL

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier DGAC :

`cd sirh-paye-data/dgac`

3. Transférer les fichiers de l'archive "DGAC.zip" sur le serveur distant :

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_ADRESSE.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_BANQUE.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_CARRIERE.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_CIVIL.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_NBI.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_PENSION.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_POSITION.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_PROCHAIN.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_RETRAITE.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_TEMPS.txt`

`put <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_TG.txt`

### SUR LA VM DU SERVEUR SFTP

0. Télécharger les fichiers sur la VM depuis ton poste local :

`scp -rf <DESKTOP_DGAC_REPOSITORY_LOCATION>/DGAC/MQD_DONNEES_GA_*.txt login@10.200.xx.yyy:/tmp/DGAC/`

1. Se connecter sur la VM :

`ssh login@10.200.xx.yyy`

2. Se connecter sur le serveur distant :

`sftp -P 22 sftpuser-mqdsirh@localhost`

3. Se positionner dans le dossier DGAC :

`cd sirh-paye-data/dgac`

4. Déposer les fichiers existants en local sur le serveur SFTP :

`put /tmp/DGAC/MQD_DONNEES_GA_ADRESSE.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_BANQUE.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_CARRIERE.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_CIVIL.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_NBI.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_PENSION.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_POSITION.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_PROCHAIN.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_RETRAITE.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_TEMPS.txt`

`put /tmp/DGAC/MQD_DONNEES_GA_TG.txt`
