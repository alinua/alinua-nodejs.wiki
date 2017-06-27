# Projets

| Nom         | Type    | Description                        |
| ----------- |:-------:| ---------------------------------- |
| **id**      | string  | Identifier unique                  |
| status      | boolean | Validité du projet                 |
| date        | date    | Date de publication du projet      |
| description | json    | Description du projet              |
| members     | list    | Membres ayant contribués au projet |
| owner       | string  | Propriétaire du projet             |

## Routes disponibles

### Lister les projets

| Hyperliens                       | Méthode |
| -------------------------------- |:-------:|
| `http://localhost:3000/projects` | GET     |

Les données seront de la forme:

```
[
    {
        "id": 1,
        "status": true,
        "date": "2017-05-19 08h22",
        "title": "AlinUA",
        "description": {
            "url": "https://github.com/alinua",
            "content": "Students social network project"
        },
        "members": [
            "mast3rinf0"
        ],
        "owner": "mast3rinf0"
    }, { ... }
]

```

### Récupérer un projet

| Hyperliens                                   | Méthode |
| -------------------------------------------- |:-------:|
| `http://localhost:3000/projects/project/:id` | GET     |

L'*id* représente donc l'identifier unique du projet. Un appel à cet hyperlien retournera une structure de la forme:

```
[
    {
        "id": 1,
        "status": true,
        "date": "2017-05-19 08h22",
        "title": "AlinUA",
        "description": {
            "url": "https://github.com/alinua",
            "content": "Students social network project"
        },
        "members": [
            "mast3rinf0"
        ],
        "owner": "mast3rinf0"
    }
]

```

### Éditer un projet

| Hyperliens                            | Méthode |
| ------------------------------------- |:-------:|
| `http://localhost:3000/projects/edit` | POST    |

Les données à fournir à cet hyperlien permettent de définir les données à modifier.

Par exemple, il est possible de modifier le statut d'un projet via la structure suivante:

```
{
    "id": 1,
    "status": false
}
```

### Supprimer un projet

| Hyperliens                              | Méthode |
| --------------------------------------- |:-------:|
| `http://localhost:3000/projects/delete` | POST    |

Pour supprimer un projet, il suffit de fournir à la requête de suppression la structure JSON suivante:

```
{
    "id": "ID_DU_PROJET"
}
```