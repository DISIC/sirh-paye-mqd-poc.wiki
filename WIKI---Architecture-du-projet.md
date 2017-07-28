1. Aperçu de la solution

La plateforme de mise en qualité des données SIRH / PAY propose plusieurs fonctionnalités comme indiqué dans l’architecture ci-après :

[Aperçu des fonctionnalités de la solution](https://groupes.modernisation.gouv.fr/share/proxy/alfresco/slingshot/node/content/workspace/SpacesStore/b950a993-7ab8-476a-9d1f-0bdfd71985ef/POC%20MQD%20SIRH-PAY%20-%20Fonctionnalit%c3%a9s%20Solution.png)

2. Architecture fonctionnelle et logicielle

Les applications de l'outil MQD SIRH / PAY sont :
- Le module **Repository** permet le stockage des données de manière pérenne et de garantir un accès sécurisé.
- L’application **Supplier** permet de vérifier l’intégrité des données RH et PAY, d'agréger les informations en vue de détecter des écarts et de remonter des anomalies et des alertes.
- L'application **Reporting** permet de restituer les écarts constatés et d'assurer les fonctionnalités auprès des utilisateurs en fonction de leur profil.
- La zone de **Storage** est chargée de stocker les informations pivot provenant des SIRH et du service PAY pour redistribuer l’information auprès des gestionnaires.
- Le module de **Logs** permet la transformation des traces, la génération de statistiques, de reporting et du stockage de l'historique des actions réalisées sur les différentes autres applications.

[Schéma Architecture Fonctionelle](https://groupes.modernisation.gouv.fr/share/proxy/alfresco/slingshot/node/content/workspace/SpacesStore/7233a6ad-0779-48b4-8f4a-6a1d115f44a3/POC%20MQD%20SIRH-PAY%20-%20Architecture%20Fonctionnelle.png)

Les composants logiciels formant chaque application sont :
- L’application **Données SIRH / PAY** composée de : 
    - le serveur SFTP pour le dépôt des fichiers SIRH, PAY et des comptes utilisateurs de l'IHM.
    - le composant Java-Tomcat Supplier contenant les batches d’interrogation du serveur SFTP, le traitement des données et l'enregistrement des données.
    - la base de données MongoDB pour le stockage des données formatées.
- L’application **IHM Restitution** composé de :
    - le composant Java-Tomcat-JSF-Primefaces Reporting pour la consultation et la manipulation des données.
- L’application **Historique des Actions / Statistiques** composé de :
    - le gestionnaire de logs Logback pour la création des traces.
    - le collecteur de logs Logstash pour les batches de collecte et de transformation des traces.
    - la base de données ElasticSearch pour le stockage des traces utilisées dans le cadre de traçabilité d'un historique (avec purge régulière) des actions serveurs et utilisateurs ainsi que pour la génération de statistiques.

[Cartographie Logicielle](https://groupes.modernisation.gouv.fr/share/proxy/alfresco/slingshot/node/content/workspace/SpacesStore/aa189f10-4414-4c22-9fdc-3afdad950836/POC%20MQD%20SIRH-PAY%20-%20Cartographie%20Logicielle.png)

3. Choix logiciels de la solution

3.1 Logiciel des postes de travail
- Langage de programmation : Java 8
- Serveur web : Apache Tomcat 8.0
- Outil de build : Maven 3
- Base de données : MongoDB 3.4
- Virtualiseur : Oracle VM VirtualBox 5.1
- Plate-forme de développement : GitHub

La compatibilité des IHM liée au navigateur des postes de travail est assurée sur :
- IE 8-9-10-11
- Safari
- Firefox
- Chrome
- Opera

3.2 Logiciel des serveurs

Le choix d'OCTO Technology est lié à des outils open source éprouvés et à leur flexibilité :
- Langage de programmation IHM : Java 8, Spring 4.3, Spring Security 4.2, JSF 2.2 et Primefaces 6.1
- Langage de programmation Back-Office : Java 8, Spring 4.3 et Spring Integration 4.3
- Outil de build : Maven 3
- Serveur web : Apache Tomcat 8.0
- Base de données : MongoDB 3.4 et Elasticsearch 5.5
- Repertoire sécurisé des données : Serveur SFTP (avec OpenSSH)
- Système d’exploitation : CentOS 7

4. Sites concernés par la plate-forme

Les sites concernés sont :
- Un site de démo / recette (tests et de qualification) situé chez l’hébergeur des MSO auquel accèdent les Partenaires et les acteurs du projet.
Un poste bureautique est mis à disposition dans les locaux des MSO

5. Administration

5.1 Gestion des droits d’accès aux applications métiers.

Elle est faite au travers des applications métier.
Une matrice des rôles et des applications est à dresser.

5.2 Gestion des droits d’accès aux logiciels techniques.

Elle est faite au travers des outils installés par l’hébergeur des MSO dans le cadre de :
- Java
- Maven
- MongoDB
- Elasticsearch
- Apache Tomcat (partiellement)

Elle est faite au travers des outils installés par OCTO Technology dans le cadre de :
- Serveur SFTP
- Apache Tomcat (partiellement)

6. Exploitabilité

L’exploitabilité du système est assurée par une architecture séparant les couches métier des couches techniques, avec peu de couplage entre les composants, des moyens de déploiement et des outils d’exploitation.

6.1 Exploitabilité du logiciel

L’utilisation de logiciels open source, du framework Java et de scripts shell garantissant une intégration quasi-continue des modules.
Une gestion de configuration est intégrée.

Pour le déploiement, un script shell permet le déploiement de configurations sur l'environnement de démo en quelques secondes. Son utilisation garantit l'idempotence des déploiements.
L'intérêt de cette solution réside dans sa simplicité de mise en place et sa maintenabilité.

7. Sécurité

7.1 Cloisonnement des environnements

L'ensemble de la sécurité de l'environnement de démo est géré par l'hébergeur des MSO.

7.2 Chiffrement

Les données et les flux sont confidentiels.
Les données sont stockées sur le gestionnaire électronique de documents Alfresco accessible sur autorisation des ministères.
Chaque document sensible est protégé par un mot de passe connu que par certains membres des équipes du projet.
Il n’y a pas de chiffrement des données stockées dans le Datacenter.

7.3 Authentification

Elle concerne les postes-utilisateurs, les serveurs et les systèmes externes à l'outil MQD :
- Authentification des utilisateurs par le module Reporting de chaque composant applicatif,
- Authentification du serveur par certificat SSL ou mot de passe,
- Connexion SFTP au serveur contenant les données : accès par mot de passe

7.4 Zone d’accès au SI

Les dispositifs de protection des accès du SI (pare-feu, filtrage réseau) sont fournis par l’hébergeur des MSO.