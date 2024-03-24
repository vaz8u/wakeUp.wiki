# Configuration

## Configuration de l'Environnement
Le projet à été crée en utilisant **VSCode** comme éditeur de code.

Pour débuter sur le projet : 
* Récupérez le projet sur la page Github du projet correspondant à sa branche **develop**.
* Installez la **lts** de **nodeJS** sur le [site](https://nodejs.org/en) si ce n'est pas déjà fait.
* Ouvrez un terminal à la racine du projet et faites la commande : `npm install` qui va créer le dossier node_modules et télécharger les dépendances du projet (⚠️ fichier volumineux).

## Variables d'Environnement
Ce projet utilise des variables d'environnement, notamment pour les clés API (voir le wiki associé [ici](https://github.com/vaz8u/wakeUp/wiki/Services#comment-r%C3%A9cup%C3%A9rer-la-cl%C3%A9-api)).

Il faut récupérer le fichier `.env` auprès d'un développeur du projet.

### API
Pour pouvoir utiliser l'API, un fichier .env.example est fourni :
```
JWT_SECRET=# Chaine utilisée pour créer un JWT lors de la connexion
DB_CONNECTION=# Chaine de connexion à la base de donnée
```
Ce fichier peut être renommé en `.env.development` ou `.env.production`.

### EAS
Nous avons utilisé [Expo Application Services](https://expo.dev/eas) pour essayer de déployer l'application et récupérer un token pour mettre en place les notifications sur l'application.

Lors du premier lancement du projet, il est possible qu'il demande des identifiants pour EAS, les voici (il peuvent s'ajouter au .env).
```
EXPO_USERNAME="vaz8u"
EXPO_PASSWORD="vaz8u-wakeup"
```