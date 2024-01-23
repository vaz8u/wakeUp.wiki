Une API interne a été développée avec [NestJs](https://nestjs.com/) afin de cacher des clé d'API en son sein.

# Fonctionalités
- Opérations CRUD sur un compte
- Connexion via mot de passe + identifiant

# Configuration
Avant de pouvoir utiliser l'API, il faut la [configurer](https://github.com/vaz8u/wakeUp/wiki/Configuration#api)

# Lancer l'API
Il existe 4 scripts pour lancer l'API :
```json
"start": "NODE_ENV=development nest start",
"start:dev": "NODE_ENV=development nest start --watch",
"start:debug": "NODE_ENV=development nest start --debug --watch",
"start:prod": "NODE_ENV=production node dist/main",
```
Pour lancer respectivement en mode `development` ou `production`, il faut avoir un `.env.development` ou `.env.production`.

# Utiliser l'API
En mode `development`, vous pouvez tester l'API via le playground mis à disposition à l'adresse [http://localhost:3000/graphql](http://localhost:3000/graphql). Cet environnement contient toute la documentation nécessaire à l'utilisation de cette API. 

