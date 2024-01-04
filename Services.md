# Api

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
* **[Notifee](https://notifee.app/)** : 👍 

On utilise le module **Notifee** qui est le plus complet, simple et déployable sur iOS & Android avec une bonne [documentation](https://notifee.app/react-native/docs/installation).