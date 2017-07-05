- Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

0. Démarrer la machine virtuelle :

`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier CALENDRIER :

`cd sirh-paye-data/calendrier`

3. Télécharger le fichier existant en local :
https://groupes.modernisation.gouv.fr/share/page/site/gouvernance-sirh-paye/documentlibrary#filter=path%7C%2FCAPITALISATION%2FMQDRH%2520-%2520initiatives%2520sur%2520la%2520qualit%25E9%2520des%2520donn%25E9es%2F50%2520Outillage%2520MQD%2FOutils%2520-%2520POC%2520Aide%2520aux%2520acteurs%2520RH%2FDonn%25E9es%2FCalendrier%2520de%2520gestion%7C&page=1

`put <DESKTOP_CALENDRIER_REPOSITORY_LOCATION>/Calendrier\ de\ Gestion/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ DGAC\ -\ Sous-direction\ x\ -\ v0.3.csv`

`put <DESKTOP_CALENDRIER_REPOSITORY_LOCATION>/Calendrier\ de\ Gestion/SIRH-POC\ outils\ -\ calendrier\ de\ gestion\ MSO\ -\ Sous-direction\ x\ -\ v0.2.csv`
