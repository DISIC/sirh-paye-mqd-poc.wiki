1. Création d'une nouvelle version stable du projet :

- Récupérer le code source du projet à partir de la branche à livrer (par défaut : master) :

`git clone -b <BRANCH_NAME> git@github.com:DISIC/sirh-paye-mqd-poc.git`

- Opérer une montée de version du projet :

`mvn release:clean release:prepare -Dtag=tag-[CURRENT-RELEASE-VERSION] -DreleaseVersion=[CURRENT-RELEASE-VERSION] -DdevelopmentVersion=[NEXT-RELEASE-VERSION]-SNAPSHOT`

`mvn release:clean`

Cette opération permet de :
- Créer un TAG [CURRENT-RELEASE-VERSION] du projet dans l'état actuel des travaux sur la BRANCH.
- Monter de version la version de développement vers [NEXT-RELEASE-VERSION]-SNAPSHOT sur la BRANCH.

https://github.com/DISIC/sirh-paye-mqd-poc/blob/master/mqd-root-project/README.md

2. Procéder à la livraison du TAG [CURRENT-RELEASE-VERSION] sur l'environnement de démo :

_Pré-requis :_

- Câbler son ordinateur sur le réseau MSO
- Se connecter à la VM de l'environnement de démo :

`ssh login@10.200.xx.yyy`

- Installer la version [CURRENT-RELEASE-VERSION] du projet sur la VM :

`cd /tmp`

`./livraison-projet.sh [CURRENT-RELEASE-VERSION]`

3. Vérifier le bon déroulement de la livraison

- Vérifier que les composants se sont bien démarrés et leur date de démarrage :

`ps aux | grep tomcat`

- Vérifier qu'il n'y a pas de message d'erreur dans les logs :

`tail -f /var/data/tomcat/supplier/logs/catalina.out`

`tail -f /var/data/tomcat/reporting/logs/catalina.out`

- Accéder au composant reporting via un navigateur web et vérifier la version déployée dans la page d'authentification :

`http://10.200.xx.yyy:8080/reporting/`