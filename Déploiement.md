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

## Déploiement sur une Raspberry PI4
Un membre du groupe disposant d'une raspberry pi4 chez soit, nous avons décidé de déployer notre code dessus et de lancer son exécution pour y accéder via l'adresse ip publique.

## Instructions de Déploiement


Comment déployer l'application en production.