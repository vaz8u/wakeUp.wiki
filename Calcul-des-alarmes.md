# calculAlarme
Le fichier **calculAlarmeService.ts** contient un algorithme qui permet de calculer l'heure d'activation d'une alarme.

Point clé de l'application, cet algorithme va récupérer les différentes informations donnés par l'utilisateur pour atteindre l'objectif principal de l'application.

## Données utilisées
Pour ce faire, l'algorithme prend en entrée 4 entiers :

* `debutTravail` : heure de début de travail en minutes (à partir de 0h00)
* `tempsTrajet` : temps du trajet en minutes
* `tempsReveil` : temps pour se réveiller en minutes
* `tempsArriver` : temps pour arriver au lieu en minutes

`debutTravail` est un entier qui constitue l'heure en minutes, où par exemple 0h00 = 0 et 1h00 = 60

`tempsReveil` et `tempsArriver` sont des entiers donnés par l'utilisateur

`tempsTrajet` est donnée par le service [Trajet](https://github.com/vaz8u/wakeUp/wiki/Services#trajet)

## Calcul
Résultat = `debutTravail - (tempsTrajet + tempsReveil + tempsArriver)`

Si le résultat est inférieur à 0, on ajoute 1300 (soit un jour en minutes) au résultat, cela signifie que l'alarme s'allumera la veille.

## Résultat
La fonction retourne finalement l'heure d'activation de l'alarme en minutes.

