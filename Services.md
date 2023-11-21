# Api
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