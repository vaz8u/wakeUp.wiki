# Architecture

## Structure du Projet
Une vue d'ensemble de la structure des répertoires et des fichiers.

```mermaid
graph
  dev-mobile-m2-->app
  dev-mobile-m2-->assets
  assets-->fonts
  assets-->images
  dev-mobile-m2-->components
  dev-mobile-m2-->constants
  dev-mobile-m2-->services
  dev-mobile-m2-->wake-up-api
  wake-up-api-->src
  wake-up-api-->test
```

Un diagramme Use Case de notre application.

![use_case drawio](https://github.com/vaz8u/wakeUp/assets/59067368/70b6527d-7545-495b-a428-daf5f483d30a)

## Composants Principaux
Le dossier `dev-mobile-m2` contient la logique de l'application mobile. Le dossier `wake-up-api` contient la logique de l'API.
Nous utilisons graphql pour l'API.
Nous utilisons mongodb pour la base de données.

## Architecture de la base de données
Notre base de données est représentées par deux classes:
  - une classe Alarm représentant les informations d'une alarme
  - une classe Account représentant les informations d'un utilisateur

Diagramme de classe:
```mermaid
classDiagram
class Alarm {
  String id
  String name
  Date triggeredDate
  Boolean alarmSound
  Boolean vibratorSound
  Boolean activated
  getName() String
  setName(String name)
  getTriggeredDate() Date
  setTriggeredDate(Date triggeredDate)
  getAlarmSound() Boolean
  setAlarmSound(Boolean alarmSound)
  getVibratorSound() Boolean
  setVibratorSound(Boolean vibratorSound)
} 
class Account {
  String id
  String username
  String password
}
Alarm "1" -- "*" Account

```


# Modèles 
### Interface NotifAlarme

L'interface `NotifAlarme` représente une notification d'alarme.

**Propriétés**
- `id: string` : L'identifiant unique de la notification.
- `title: string` : Le titre de la notification.
- `body: string` : Le corps du message de la notification.
- `date: Date` : La date à laquelle la notification doit être déclenchée.
- `sound: string|boolean` : Le son à jouer lors de la déclenchement de la notification. Si c'est un boolean, il indique si le son doit être joué ou non.
- `data: any` : Les données supplémentaires associées à la notification.
- `vibrate: number[]|boolean` : Le motif de vibration à utiliser lors de la déclenchement de la notification. Si c'est un boolean, il indique si la vibration doit être utilisée ou non.

### Classe Alarme

La classe `Alarme` est une classe centrale dans notre projet. Elle représente une alarme qui peut être configurée par l'utilisateur pour gérer différents aspects de son voyage.

**Propriétés**
- `name: string` : Le nom de l'alarme.
- `transportMethod: string` : Le moyen de transport utilisé pour le voyage.
- `departure: string` : Le lieu de départ.
- `arrival: string` : Le lieu d'arrivée.
- `wakeUpTime: string` : Le temps en plus pour se réveiller.
- `arriveTime: string` : Le temps en plus pour arriver sur place.
- `repetition: boolean` : Indique si l'alarme doit être répétée.
- `days: boolean[]` : Les jours de la semaine où l'alarme doit être déclenchée.
- `arrivalTime: string` : L'heure d'arrivée prévue.
- `departureTime: string` : L'heure de départ prévue.
- `triggeredDate: string` : La date à laquelle l'alarme a été déclenchée.
- `alarmSound: boolean` : Indique si le son de l'alarme doit être activé.
- `vibratorSound: boolean` : Indique si le son du vibreur doit être activé.
- `activated: boolean` : Indique si l'alarme est activée.

**Méthodes**
- `constructor(name: string)` : Le constructeur de la classe. Il initialise le nom de l'alarme.
- `setXXX(...)` : setters pour tout les membres de la clases.
- `valide(): boolean` : Vérifie si les informations essentielles de l'alarme sont bien définies.
- `tostring(): string` : Retourne une représentation sous forme de chaîne de caractères de l'alarme.

### Classe Evenement

La classe `Evenement` représente un événement dans le calendrier.

**Propriétés**
- `titre: string` : Le titre de l'événement.
- `startDate: Date` : La date de début de l'événement.
- `endDate: Date` : La date de fin de l'événement.
- `location: string` : Le lieu de l'événement.
- `description: string` : La description de l'événement.
- `calendrier: string` : Le calendrier associé à l'événement.

**Méthodes**
- `constructor(_titre: string, _startDate: Date, _endDate: Date, _location: string, _description: string, _calendrier: string)` : Le constructeur de la classe. Il initialise toutes les propriétés de l'événement.
- `toString(): string` : Retourne une représentation sous forme de chaîne de caractères de l'événement.

### Classe Calendrier

La classe `Calendrier` représente un calendrier qui contient plusieurs événements.

**Propriétés**
- `evenements: Evenement[]` : La liste des événements dans le calendrier.
- `nom: string` : Le nom du calendrier.
- `couleur: string` : La couleur associée au calendrier.

**Méthodes**
- `constructor(_evenements: Evenement[], _nom: string, _couleur: string)` : Le constructeur de la classe. Il initialise toutes les propriétés du calendrier.

