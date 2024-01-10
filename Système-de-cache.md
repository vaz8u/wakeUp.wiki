# Concept
Nous souhaitons implémenter un système de cache afin que l'utilisateur puisse utiliser l'application sans avoir besoin de connexion internet.

Le principe serait de charger une unique fois les données au démarage de l'application et de pouvoir continuer à l'utiliser de manière normale. Lorsque la connexion internet est de nouveau disponible, nous synchroniserions les données avec la base de données.

Dans le cas où l'utilisateur fermerait l'application sans avoir de connexion internet, il faudrait enregistrer les données afin que lorsqu'il rouvre l'application, les données modifiées ne soient pas perdues.

Cela implique donc qu'il faut implémenter un mode hors ligne. Ce mode chargerait à partir d'un fichier local les données qui n'ont pas été synchronisées avec la base de données.
