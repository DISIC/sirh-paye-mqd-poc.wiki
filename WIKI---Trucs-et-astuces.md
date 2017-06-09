Insérer un ou plusieurs fichiers sur le serveur SFTP distant :

0. Démarrer la machine virtuelle:
`VirtualBox > Démarrer`

1. Se connecter sur le serveur distant :

`sftp -P 2222 sftpuser-mqdsirh@localhost`

2. Se positionner dans le dossier Pay:
`cd sirh-paye-data/pay`

3. Télécharger le fichier existant en local :

`put "/home/alexandre/Desktop/DINSIC\ -\ SIRH-MQD/PAY/Etat\ Civil.csv" .`

`mput "/home/alexandre/Desktop/DINSIC\ -\ SIRH-MQD/PAY/*.csv" .`

