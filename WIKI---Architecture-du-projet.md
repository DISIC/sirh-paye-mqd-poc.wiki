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

3. Organisation technique

3.1 Structure multi-modulaire

Le projet respecte les bonnes pratiques Maven et de gestion de configuration actuelles :

mqd-root-project : répertoire racine du code source
- parent - ce module contient : 
    - le gestionnaire des versions des dépendances Maven
    - les configurations par défaut des plugins Maven
    - les configurations du SCM
    - le plugin de gestion du versioning du projet
- commons - ce module contient l'ensemble des éléments partagés par les modules applicatifs  : 
    - exchanges - ce module contient :
         - les objets DTO n'ayant aucune adhérence à aucune technologie autre que Java
         - les énumérations
         - les constantes du système
    - storage - ce module contient :
         - la couche BC (Business Controller) gérant le mécanisme de transactions via AOP (N/A avec MongoDB)
         - la couche DAO (Data Access Object) gérant les opérations CRUD avec la base de données MongoDB
         - les différentes entités MongoDB pour gérer les collections et leurs documents
         - les fabriques permettant de convertir une entité en objet DTO et vice-versa
    - test - ce module contient :
         - la gestion des dépendances pour les tests unitaires et les tests de pseudo-intégration
    - traces - ce module contient :
         - les fabriques de logs permettant de structurer les logs de manière uniforme (respecte un pattern)
         - la façade des logs pour générer une trace dans les logs
    - utils - ce module contient :
         - les classes utilitaires
- reporting
    - config - ce module contient :
        - les filtres Maven chacun associé à un profil
        - les templates de fichiers à filtrer lors de la génération du livrable (configurations Tomcat, fichiers applicatifs externes, scripts de déploiement)
    - api - ce module contient :
        - la couche réunissant les interfaces Java
    - persistence - ce module contient :
         - la couche BC (Business Controller) gérant le mécanisme de transactions via AOP (N/A avec Elasticsearch)
         - la couche DAO (Data Access Object) gérant les opérations CRUD avec la base de données Elasticsearch
         - les différentes entités Elasticsearch pour gérer les collections et leurs documents
         - les fabriques permettant de convertir une entité en objet DTO et vice-versa
    - core - ce module contient :
        - la couche service gérant les traitements métiers (controllers)
    - routing - ce module contient :
        - la couche de routage des données entre les services métiers et les endpoints
    - webapp - ce module contient :
        - la couche de gestion des composants graphiques
        - la couche de contrôle de la restitution des données de l'utilisateur et des actions utilisateurs côté Front
        - les différents modèles de vue JSF/Primefaces pour gérer l'affichage des données côté Front
        - les fabriques permettant de convertir un modèle de vue en objet DTO et vice-versa
        - la gestion de la sécurité de l'application et l'authentification à l'outil
        - les informations de configuration et de déploiement de l'application Web
- supplier
    - config - ce module contient :
        - les filtres Maven chacun associé à un profil
        - les templates de fichiers à filtrer lors de la génération du livrable (configurations Tomcat, fichiers applicatifs externes, scripts de déploiement, scripts d'installation du serveur SFTP)
    - api - ce module contient :
        - la couche réunissant les interfaces Java
    - core - ce module contient :
        - la couche service gérant les traitements métiers (controllers)
    - routing - ce module contient :
        - la couche de routage des données entre les services métiers et les endpoints
    - webapp - ce module contient :
        - la couche de gestion des clients web services
        - les informations de configuration et de déploiement de l'application Web

3.2 Profils existant dans Maven

Il existe 2 profils Maven dans la structure du projet.

Chacun d'entre eux étant associé à un environnement :
- local (par défaut) : poste de développement
- demo : site de démo / recette

3.3 Inter-dépendance entre les couches

    1. Fichiers XHTML / CSS / JS et Images (webapp) : gestion de l'affichage des composants Primefaces et JSF
    2. Bean (webapp) : contrôleur des actions utilisateurs
    3. Service (core) : traitement métiers sur les données transitées
    4. BC (commons:storage pour MongoDB OU persistence pour Elasticsearch) : appel simple ou multiples des méthodes CRUD de la couche DAO
    5. DAO (commons:storage pour MongoDB OU persistence pour Elasticsearch) : opérations CRUD vers la base de données

Les modules qui n'apparaissent sont transverses à ces différentes couches.

4. Sites concernés par la plate-forme

Les sites concernés sont :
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

Elle concerne les postes-utilisateurs, les serveurs et les systèmes externes à l'outil MQD :
- Authentification des utilisateurs par le module Reporting de chaque composant applicatif,
- Authentification du serveur par certificat SSL ou mot de passe,
- Connexion SFTP au serveur contenant les données : accès par mot de passe

7.4 Zone d’accès au SI

Les dispositifs de protection des accès du SI (pare-feu, filtrage réseau) sont fournis par l’hébergeur des MSO.