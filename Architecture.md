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