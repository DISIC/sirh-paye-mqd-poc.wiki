- Télécharger les fichiers CSV du MSO et/ou de la DGAC suivants :

-> "SIRH-POC outils - calendrier de gestion DGAC - Sous-direction x - v[X.X].csv"

-> "SIRH-POC outils - calendrier de gestion MSO - Sous-direction x - v[X.X].csv"

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/documentlibrary#filter=path%7C%2FCAPITALISATION%2FMQDRH%2520-%2520initiatives%2520sur%2520la%2520qualit%25E9%2520des%2520donn%25E9es%2F50%2520Outillage%2520MQD%2FOutils%2520-%2520POC%2520Aide%2520aux%2520acteurs%2520RH%2FDonn%25E9es%2FCalendrier%2520de%2520gestion%7C&page=1

- Placer les fichiers CSV dans votre répertoire local : <DESKTOP_CALENDRIERS_REPOSITORY_LOCATION>/CALENDRIERS

- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

### SUR UN POSTE DE DÉVELOPPEMENT LOCAL

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier CALENDRIER :

`cd sirh-paye-data/calendrier`

3. Télécharger le fichier existant en local :

`put <DESKTOP_CALENDRIERS_REPOSITORY_LOCATION>/CALENDRIERS/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ DGAC\ -\ Sous-direction\ x\ -\ v[X.X].csv`

`put <DESKTOP_CALENDRIERS_REPOSITORY_LOCATION>/CALENDRIERS/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ MSO\ -\ Sous-direction\ x\ -\ v[X.X].csv`

### SUR LA VM DU SERVEUR SFTP

0. Télécharger les fichiers sur la VM depuis ton poste local :

`scp -rf <DESKTOP_CALENDRIERS_REPOSITORY_LOCATION>/CALENDRIERS/* login@10.200.xx.yyy:/tmp/CALENDRIERS/`

1. Se connecter sur la VM :

`ssh login@10.200.xx.yyy`

2. Se connecter sur le serveur distant :

`sftp -P 22 sftpuser-mqdsirh@localhost`

3. Se positionner dans le dossier Pay :

`cd sirh-paye-data/pay`

4. Déposer les fichiers existants en local sur le serveur SFTP :

`put /tmp/CALENDRIERS/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ DGAC\ -\ Sous-direction\ x\ -\ v[X.X].csv`

`put /tmp/CALENDRIERS/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ MSO\ -\ Sous-direction\ x\ -\ v[X.X].csv`
