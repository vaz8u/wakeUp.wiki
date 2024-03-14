# Technologies de l'API
Nous utilisons le framework **NestJS**, qui permet de développer des applications backend aisément. L'intérêt d'utiliser ce framework est qu'il permet d'intégrer de nombreux framework entre eux de manière simple pour profiter de leur avantages combinés.

De manière générale, nous avons essayé d'utiliser les technologies les plus connues et les plus utilisées afin de profiter un maximum de la maintenance de ces librairies par la communauté.

## La fonctionnalité de serveur
Pour exister en tant que serveur, NestJS utilise par défaut le framework **Express**. Nous avons donc un serveur opérationnel.

## L'API Graphql
Pour l'intégration d'une API Graphql, NestJS recommande l'utilisation de **Apollo Server** qui est simplement un framework permettant la création d'un serveur Graphql, ainsi que la maintenance d'une documentation et d'un environnement de test de l'API. Ce sont des caractéristiques qui ne sont pas essentielles mais qui permettent de faciliter le développement d'une application.

## L'intégration de la base de données
Concernant l'intégration à la base de données, nous utilisons le module **Mongoose** pour la liaison et l'ORM. C'est une librairie des plus utilisées en ce qui concerne les bases de données Mongo. La raison pour laquelle nous utilisons mongodb est pour l'utilisation de mongo atlas, qui nous permet de mettre en ligne une base de données sur un serveur proposé sans avoir à en payer un.
MongoDB est une technologie simple à utiliser et intuitive du fait qu'il s'agisse d'une base de données non relationnelle.
Dans cette base de données, nous enregistrons les alarmes et les informations des comptes utilisateurs, qui sont représentés par deux modules distincts au sien du serveur.

## La sécurité de l'API
Nous avons décidé d'utiliser les JWT afin de garantir l'accès à certaines ressources de l'API. Nous aurions pu aussi utiliser les sessions, cependant, il peut y avoir des soucis de performance sur des applications grandissantes. Le seul inconvénient des JWT est qu'on ne peut pas révoquer un accès tant qu'il n'est pas expiré. Nous avons donc implémenté une blacklist au sein du serveur pour palier à cette contrainte.
Un utilisateur s'authentifie avec un identifiant et un mot de passe, ce qui lui génère un JWT valable 1 heure. Toutes les routes de l'API demandent un JWT pour valider l'accès à la route, sauf la page d'authentification.
Les mots de passe sont hashés avec la librairie **bcrypt**, qui est aussi très connue.
