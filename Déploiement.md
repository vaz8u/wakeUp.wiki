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