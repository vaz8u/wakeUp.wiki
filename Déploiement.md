# Déploiement
Afin de mettre à disposition notre API pour nos utilisateurs, nous avons voulu la déployer sur un serveur. Nous allons présenter les différentes solutions étudiées.

## Azure
Nous avons tout d'abord voulu déployer notre application sur les services Azure. Nous avons opté pour cette solution en premier car elle paraissait simple à mettre en place et gratuite.
Dans la pratique, nous n'avons pas pas réussi à déployer notre solution sur la plateforme. Nous avons suivi un tutoriel de la plateforme pour déployer une application NodeJS ([voir lien](https://learn.microsoft.com/en-us/azure/app-service/quickstart-nodejs?tabs=windows&pivots=development-environment-vscode)). Nous avons d'abord tenté de déployer avec le portail web pour la création et fileZilla pour le déployement du code mais nous n'avons pas réussi à réaliser le déployement à cause de problèmes d'authentification
![Capture d’écran du 2024-03-18 15-21-41](https://github.com/vaz8u/wakeUp/assets/71125325/e6883126-48c2-4c98-96ce-6ebd490b3577).

Nous avons ensuite essayé avec Visual Studio code directement (création de l'application + déployement). La création et le déploiement ont été réalisés avec succès, mais l'application ne se lançait pas.
![image](https://github.com/vaz8u/wakeUp/assets/71125325/338868b3-bc5e-4ce2-b610-960a9a7f1dba)
Nous avons donc essayé de changer le script de démarrage, de définir des variables d'environnement directement sur le portail azure, mais rien changeait, l'application ne s'est jamais exécutée.

Nous en sommes donc venus à utiliser une autre méthode.

### Problèmes avec Azure
Dans un premier temps, nous avons fait des recherches pour stocker les clés Api et autres secrets de l'application, tout comme le déploiement de la BDD.
Or pour lier le back de l'application en React Native à Azure, il était conseillé d'utiliser [React Native Azure Auth](https://github.com/vmurin/react-native-azure-auth). 

Cependant, cette librairie n'était pas compatible avec notre projet, même si tout les éléments étaient configurés sur Azure, soit la CosmosDB pour la base de données, un coffre de clés pour garder les secrets tout ça dans un groupe de ressources.

Une des solutions aurait été de faire une Api avec des requêtes HTML mais cela aurait pris plus de temps et un inconvenant supplémentaire, c'est pour cela que l'on a décidé d'utiliser notre propre Api.

## Déploiement sur une Raspberry PI4
Un membre du groupe disposant d'une raspberry pi4 chez soit, nous avons décidé de déployer notre code dessus et de lancer son exécution pour y accéder via l'adresse ip publique.

# Workflows
## Apk
Ce workflow automatise le processus de construction et de publication de l’APK de l’application chaque fois qu’une pull request est créée sur la branche develop. Cela permet de s’assurer que l’application peut être correctement construite avant de fusionner les modifications dans la branche principale. Voici ce que fait chaque étape : 
* Checkout repository : Cette étape utilise l’action actions/checkout@v3 pour obtenir une copie du code source du dépôt sur le runner.
* Set up JDK 11 : Cette étape utilise l’action actions/setup-java@v2 pour installer la version 11 de JDK (Java Development Kit) sur le runner. La distribution adoptée est ‘adopt’.
* Set up Node : Cette étape utilise l’action actions/setup-node@v3 pour installer la version 20.x de Node.js sur le runner.
* Install dependencies : Cette étape exécute npm install pour installer toutes les dépendances du projet.
* Build Android release : Cette étape entre dans le répertoire android du projet, rend le script gradlew exécutable, puis exécute ./gradlew assembleRelease pour construire l’APK de l’application en mode release.
* Move APK : Cette étape crée un répertoire release (si ce n’est pas déjà fait), puis déplace l’APK construit dans ce répertoire et le renomme en wakeUp.apk.
* Upload APK : Cette étape utilise l’action actions/upload-artifact@v3 pour télécharger l’APK construit en tant qu’artefact de l’exécution du workflow. L’artefact est nommé app et le chemin d’accès à l’APK est ./release/wakeUp.apk.

## Build
Ce workflow GitHub Actions est conçu pour effectuer une analyse de code avec SonarCloud chaque fois qu’un push est effectué sur les branches main ou develop, ou qu’une pull request est créée sur la branche develop. Voici ce que fait chaque étape :
* Checkout repository : Cette étape utilise l’action actions/checkout@v3 pour obtenir une copie du code source du dépôt sur le runner. L’option fetch-depth: 0 est utilisée pour désactiver les clones peu profonds, ce qui permet une analyse plus pertinente.
* Set up node : Cette étape exécute npm install pour installer toutes les dépendances du projet.
* Test coverage : Cette étape exécute npm test -- --coverage --testResultsProcessor=jest-sonar-reporter --watchAll=false pour effectuer des tests et générer un rapport de couverture de code qui sera utilisé par SonarCloud.
* SonarCloud Scan : Cette étape utilise l’action SonarSource/sonarcloud-github-action@master pour effectuer une analyse de code avec SonarCloud. Les tokens GITHUB_TOKEN et SONAR_TOKEN sont utilisés pour authentifier l’analyse auprès de SonarCloud et GitHub.

## Ci
Ce workflow GitHub Actions est conçu pour effectuer une intégration continue (CI) pour un projet Node.js chaque fois qu’un push est effectué sur la branche develop ou qu’une pull request est créée sur la branche develop. Voici ce que fait chaque étape :
* Checkout repository : Cette étape utilise l’action actions/checkout@v4 pour obtenir une copie du code source du dépôt sur le runner.
* Set up Node.js : Cette étape utilise l’action actions/setup-node@v4 pour installer la version 20 de Node.js sur le runner. Elle active également le cache pour les dépendances npm.
* Install dependencies : Cette étape exécute npm ci pour installer les dépendances du projet à partir du fichier package-lock.json.
* Build : Cette étape exécute npm run build --if-present pour construire le projet si un script de build est présent dans le fichier package.json.
* Run tests : Cette étape exécute npm test pour lancer les tests du projet.

# SonarCloud
SonarCloud est un service d’analyse de code en ligne qui permet d’automatiser la revue de code pour détecter les bugs, les vulnérabilités et les problèmes de qualité du code.

Le projet est lié avec le dépôt Github pour qu'une analyse se fasse à chaque pull request à l'aide d'un Workflow.

L'analyse est configurée des règles spécifiques pour l’analyse de JavaScript/TypeScript.

Il nous permet aussi ajouter un badge SonarCloud au wiki GitHub pour montrer l’état de la qualité du code du projet.

## SonarCloud Quality Gate
Nous avons créé une Quality Gate personnalisée pour ce projet.
### Conditions sur le nouveau code

Les conditions sur le nouveau code s'appliquent à toutes les branches et aux Pull Requests.

| Métrique | Description | Opérateur | Valeur |
| --- | --- | --- | --- |
| Couverture | Pourcentage de code couvert par les tests | est inférieur à | 80.0% |
| Lignes dupliquées (%) | Pourcentage de lignes de code dupliquées | est supérieur à | 3.0% |
| Note de maintenabilité | Indice de facilité de maintenabilité du code | est pire que | A |
| Note de fiabilité | Indice de fiabilité du code | est pire que | A |
| Points chauds de sécurité examinés | Pourcentage de points chauds de sécurité qui ont été examinés | est inférieur à | 100% |
| Note de sécurité | Indice de sécurité du code | est pire que | A |

### Conditions sur l'ensemble du code

Les conditions sur l'ensemble du code ne s'appliquent qu'aux branches à longue durée de vie.

| Métrique | Description | Opérateur | Valeur |
| --- | --- | --- | --- |
| Couverture | Pourcentage de code couvert par les tests | est inférieur à | 80.0% |

### Résultats
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=vaz8u_dev-mobile-m2&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=vaz8u_dev-mobile-m2)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=vaz8u_dev-mobile-m2&metric=bugs)](https://sonarcloud.io/summary/new_code?id=vaz8u_dev-mobile-m2)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=vaz8u_dev-mobile-m2&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=vaz8u_dev-mobile-m2)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=vaz8u_dev-mobile-m2&metric=coverage)](https://sonarcloud.io/summary/new_code?id=vaz8u_dev-mobile-m2)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=vaz8u_dev-mobile-m2&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=vaz8u_dev-mobile-m2)

Etudes des résultats: la quality gate à échouée car les critères de Coverage de code n'ont pas été validés. 
Comme l'on peut le voir, il y a environ 3% de coverage dans le code. Le test prend en compte des fichiers qui ne peuvent pas être testés ou des fichiers qui n'ont pas d'utilité à l'être. 
Seulement quelques méthodes métiers sont testés.


## Instructions de Déploiement


Comment déployer l'application en production.