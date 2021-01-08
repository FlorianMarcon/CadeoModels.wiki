# Méthodologie de développement

Cette documentation à pour objectif de partager les méthodologies employées durant le développement. Afin de pouvoir produire un code similaire entre les développeurs.

## Organisation du code

Afin de partager les mêmes modèles de données nous avons créer tout les projets en Typescript et partageons des dépôts pour être à jour au niveau des modèles de données.

### Organisation des dépôts

> Github

> > **CadeoAPI** Dépot contenant le code source de l'API est également des différents traitement pouvant être effectués au niveau serveur.

> > **CadeoModels** Contient seulement des interfaces qui peuvent être utilisées par l'API, le Web et le Mobile.

Pour accéder au dépôt voir avec les membres du groupe.

### Organisation CadeoAPI

```
.
|-- files
|   `-- assets
|       |-- 404
|       |-- userConfirm
|       `-- userResetPassword
`-- src
    |-- CadeobaModels
    |-- database
    |   |-- Connections
    |   `-- services
    |-- express
    |   `-- router
    |-- graphql
    |   |-- decorators
    |   |-- resolvers
    |   `-- schema
    |-- scheduled-tasks
    |   `-- tasks
    |-- tests-utils
    |-- types
    `-- utils

21 directories
```

## Exécution du code ( Docker )

### Déploiement des bases de données - Initialisation
```bash
docker run --name cadeo-mysql -e MYSQL_ROOT_PASSWORD=password42! -e MYSQL_DATABASE=cadeo -p 3306:3306 -p 33060:33060 -d mysql --default-authentication-plugin=mysql_native_password
docker run --name cadeo-redis -p 6379:6379 -d redis:latest
```

### Pour travailler
```bash
docker start cadeo-mysql cadeo-redis
# Linus Mac
docker run --rm -it -v $PWD:/app -p 80:80 node /bin/bash
# Window
docker run --rm -it -v C:\Users\Aedious\Desktop\EPITECH\EIP\CadeoAPI:/app -p 80:80 node /bin/bash
cd /app
yarn install
yarn test
```

## VSCode
