# Architecture

## Structure du Projet
Une vue d'ensemble de la structure des répertoires et des fichiers.

```mermaid
graph TD
  A[Client] -->|Request| B[Server]
  B -->|Response| A
```

## Composants Principaux
Présentation des composants clés de l'application et de leur rôle.

## Architecture de la base de données
```mermaid
classDiagram
class Alarm {
  String name
  Date triggeredDate
  Boolean alarmSound
  Boolean vibratorSound
}
```