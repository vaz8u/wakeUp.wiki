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

## Composants Principaux
Le dossier `dev-mobile-m2` contient la logique de l'application mobile. Le dossier `wake-up-api` contient la logique de l'API.

## Architecture de la base de données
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