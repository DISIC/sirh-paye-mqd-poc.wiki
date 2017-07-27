- Télécharger le fichier CSV des comptes utilisateur depuis Alfresco :

-> "Utilisateur v[X.X].csv" :

https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/documentlibrary#filter=path%7C%2FCAPITALISATION%2FMQDRH%2520-%2520initiatives%2520sur%2520la%2520qualit%25E9%2520des%2520donn%25E9es%2F50%2520Outillage%2520MQD%2FOutils%2520-%2520POC%2520Aide%2520aux%2520acteurs%2520RH%2FDonn%25E9es%2FListe%2520des%2520utilisateurs%7C&page=1

- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

### SUR UN POSTE DE DÉVELOPPEMENT LOCAL

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier User :

`cd sirh-paye-data/user`

3. Télécharger le fichier existant dans le code source :

`put <DESKTOP_USERS_REPOSITORY_LOCATION>/Utilisateurs v[X.X].csv Utilisateurs.csv`

### SUR LA VM DU SERVEUR SFTP

0. Télécharger le fichier des comptes utilisateurs sur la VM depuis ton poste local :

`scp Utilisateurs v[X.X].csv root@10.200.54.183:/tmp/USERS/Utilisateurs.csv`

1. Se connecter sur la VM :

`ssh root@10.200.54.183`

2. Se connecter sur le serveur distant :

`sftp -P 22 sftpuser-mqdsirh@localhost`

3. Se positionner dans le dossier User :

`cd sirh-paye-data/user`

4. Télécharger le fichier existant dans le code source :

`put /tmp/USERS/Utilisateurs.csv`