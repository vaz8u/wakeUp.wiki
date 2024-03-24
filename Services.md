# Api externe

## Comment récupérer la clé API
Pour ne pas divulguer la clé API et compromettre le projet, nous avons utilisé les **[Variables d'environnement](https://github.com/vaz8u/wakeUp/wiki/Configuration#variables-denvironnement)** pour que la clé ne soit pas explicite dans le code.

Pour récupérer la clé API, merci de demander le fichier `.env` à un membre de l'équipe et rajouter ce fichier à la racine du projet.


## Trajet
Pour pouvoir gérer les trajets, nous utilisons une Api provenant du site [GeoApify](https://www.geoapify.com/).

### Fonctions
Le fichier trajet.ts contient 3 fonctions : 

**adresseToCoords**
>Prends en entrée 3 chaînes de caractère : le numéro, le nom de la rue, et la ville et retourne le résultat de la requête soit les coordonnées GPS correspondantes à l'adresse.

**getCoordinates**
>Récupère le résultat de adresseToCoords et transmet uniquement les coordonnés voulues, soit la latitude et la longitude.

**trajet**
>Prends en entrée deux adresses (départ et arrivée) et retourne le temps de trajet en voiture en minutes et la distance en kilomètres.
⚠️ format des adresses : `adresse = { nrue: '', rue: '', ville: '' };`

### Routing
Pour pouvoir calculer le temps de trajet et la distance entre 2 points géographiques, on utilise le Routing API de l'API utilisée.
Cette API est très puissante mais nous n'utilisons pas toutes ses fonctionnalités.

Nous proposons uniquement de choisir le mode de déplacement, le déplacement à pieds, en transports en commun ou en voiture.

Voici la requête : 

`const response = await fetch(https://api.geoapify.com/v1/routing?waypoints=${depart}|${arrivee}&mode=${mode}&apiKey=${API_KEY_TRAJET}, requestOptions);`
* waypoints: Cette partie de l’URL contient les coordonnées des points de départ et d’arrivée. Les valeurs de depart et arrivee sont insérées dynamiquement dans l’URL, formatés par la `fonction getCoordinates(adresse)`.
* mode: Ce paramètre spécifie le mode de transport (walk, transit, drive,...).
* apiKey: La clé d’API API_KEY_TRAJET est utilisée pour authentifier la requête.

Pour plus d'informations : [Routing API](https://apidocs.geoapify.com/docs/routing/#routing)

### Géocodage
Pour obtenir les coordonnées géographiques (latitude et longitude) d’une adresse, nous utilisons l’API de géocodage de Geoapify. 

Voici la requête :

`const response = await fetch(https://api.geoapify.com/v1/geocode/search?text=${adresse}&format=json&apiKey=${API_KEY_TRAJET}, requestOptions);`

* adresse: Cette partie de l’URL contient l’adresse que vous souhaitez géocoder. La valeur de adresse est insérée dynamiquement dans l’URL.
* apiKey: La clé d’API API_KEY_TRAJET est utilisée pour authentifier la requête.

Pour plus d’informations : [Géocodage API](https://www.geoapify.com/geocoding-api)

# Notification d'Alarme
Pour que l'alarme soit une vraie alarme sur le téléphone, on doit activer une notification sur le téléphone.

## Modules existants étudiés
* [react-native-push-notification](https://github.com/zo0r/react-native-push-notification) : deprecated
* [react-native-notifications](https://github.com/wix/react-native-notifications) : pas assez complet
* [Notifee](https://notifee.app/) : Incompatible (problèmes d'installation)
* [expo-notifications](https://docs.expo.dev/versions/latest/sdk/notifications/) : 👍 

On utilise le module **Expo Notifications** qui n'est le plus complet, mais simple et déployable sur iOS & Android et Expo avec une bonne documentation.

## Tokens

Les notifications ne sont testables uniquement sur un appareil physique, un pop-up d'alerte s'affiche si une notification veut être envoyée depuis un émulateur.

Un token est nécessaire pour envoyer des notifications pour plusieurs raisons :
* **Identification de l’appareil** : Le token est unique pour chaque appareil et application. Il permet au serveur de notifications de savoir à quel appareil envoyer la notification.
* **Sécurité** : Le token agit comme une sorte de clé secrète entre votre application et le serveur de notifications. Sans ce token, n’importe qui pourrait potentiellement envoyer des notifications à votre application.
* **Gestion des permissions** : Lorsqu’une application demande la permission d’envoyer des notifications à un utilisateur et que l’utilisateur accepte, le système d’exploitation de l’appareil génère un token. Cela signifie que si vous avez le token, vous avez la permission d’envoyer des notifications.

Pour pouvoir générer un token, le projectId du projet est nécessaire. Il a fallu créer un projet sur [Expo Application Services](https://expo.dev/eas) pour récupérer le projectId, pour plusieurs raisons :

* **Identification du projet** : Chaque projet sur une plateforme de notifications (comme Firebase Cloud Messaging, utilisé par Expo) a un projectId unique. Ce projectId permet à la plateforme de notifications de savoir quelles notifications appartiennent à quel projet.
* **Sécurité** : Le projectId sert de clé secrète entre votre application et le serveur de notifications. Sans le projectId, il serait possible pour des acteurs malveillants d’envoyer des notifications à votre application.
* **Gestion des services** : Le projectId est utilisé pour activer et gérer les services de notifications pour votre application sur la plateforme de notifications.

## Notifications
Pour gérer les propriétés des notifications, nous avons fait un model de classe Notification, qui peut gérer : 
* titre de l'alarme
* description
* date d'activation
* vibration
* son
* couleur lumière led (android)
* data interne

Les notifications possèdent deux boutons quand l'utilisateur appuie longtemps sur la notification ou la fait défiler vers le bas : 
* **Faire disparaitre**: efface la notification
* **Snooze** : Prévoit une nouvelle notification qui s'activera 5 minutes après le click sur ce bouton 

# Système de cache
## Concept
Nous souhaitons implémenter un système de cache afin que l'utilisateur puisse utiliser l'application sans avoir besoin de connexion internet.

Le principe serait de charger une unique fois les données au démarage de l'application et de pouvoir continuer à l'utiliser de manière normale. Lorsque la connexion internet est de nouveau disponible, nous synchroniserions les données avec la base de données.

Dans le cas où l'utilisateur fermerait l'application sans avoir de connexion internet, il faudrait enregistrer les données afin que lorsqu'il rouvre l'application, les données modifiées ne soient pas perdues.

Cela implique donc qu'il faut implémenter un mode hors ligne. Ce mode chargerait à partir d'un fichier local les données qui n'ont pas été synchronisées avec la base de données.

## Implémentation
Le package npm qui sera utilisé est [@react-native-async-storage/async-storage](https://react-native-async-storage.github.io/async-storage/docs/install)
Les données qui seront enregistrées dans le cache sont : 
- sauvegarder les préférences de thèmes
- sauvegarder la langue (si implémentée)
- fetch une seule fois les données de la bdd