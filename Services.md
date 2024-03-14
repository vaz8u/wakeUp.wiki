# Api externe

## Comment récupérer la clé API
Pour ne pas divulguer la clé API et compromettre le projet, nous avons utilisé les **[Variables d'environnement](https://github.com/vaz8u/wakeUp/wiki/Configuration#variables-denvironnement)** pour que la clé ne soit pas explicite dans le code.

Pour récupérer la clé API, merci de demander le fichier `.env` à un membre de l'équipe et rajouter ce fichier à la racine du projet.

## Trajet
Pour pouvoir gérer les trajets, nous utilisons une Api provenant du site [GeoApify](https://www.geoapify.com/).
Le fichier trajet.ts contient 3 fonctions : 

**adresseToCoords**
>Prends en entrée 3 chaînes de caractère : le numéro, le nom de la rue, et la ville et retourne le résultat de la requête soit les coordonnées GPS correspondantes à l'adresse.

**getCoordinates**
>Récupère le résultat de adresseToCoords et transmet uniquement les coordonnés voulues, soit la latitude et la longitude.

**trajet**
>Prends en entrée deux adresses (départ et arrivée) et retourne le temps de trajet en voiture en minutes et la distance en kilomètres.
⚠️ format des adresses : `adresse = { nrue: '', rue: '', ville: '' };`


# Notification d'Alarme
Pour que l'alarme soit une vraie alarme sur le téléphone, on doit activer une notification sur le téléphone.

Modules existants étudiés : 
* [react-native-push-notification](https://github.com/zo0r/react-native-push-notification) : deprecated
* [react-native-notifications](https://github.com/wix/react-native-notifications) : pas assez complet
* [Notifee](https://notifee.app/) : Incompatible (problèmes d'installation)
* [expo-notifications](https://docs.expo.dev/versions/latest/sdk/notifications/) : 👍 

On utilise le module **Expo Notifications** qui n'est le plus complet, mais simple et déployable sur iOS & Android et Expo avec une bonne documentation.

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