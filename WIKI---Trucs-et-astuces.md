- Décompresser une archive protégée par un mot de passe (e.g. DGAC) :

1. Pré-requis sous CentOS, installer les librairies suivantes :

Exécuter la commande suivante pour savoir sur quelle version de CentOS vous êtes :

`sudo cat /etc/*release`

Exécuter la commande suivante pour installer le repository EPEL associé à votre version de CentOS (e.g. CentOS 7) :

`sudo yum install -y epel-release`

`sudo rpm -U --quiet http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-9.noarch.rpm`

Exécuter la commande suivante pour vérifier que le repository EPEL est activé en regardant s'il fait parti de la liste des repositories :

`sudo yum repolist`

Exécuter la commande suivante pour installer les librairies sur votre poste de travail :

`sudo yum install -y p7zip p7zip-plugins`

2. Décompresser l'archive protégée souhaitée :

`7z x -y <ARCHIVE_NAME>.zip -aoa -o<TARGET_LOCAL_DIRECTORY> -p<ARCHIVE_PASSWORD>`

WARNING : Les caractères spéciaux (e.g. $) dans le mot de passe doivent être échappés (e.g. \\$).