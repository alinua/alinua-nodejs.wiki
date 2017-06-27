# Annonces

| Nom         | Type    | Description                          |
| ----------- |:-------:| ------------------------------------ |
| **id**      | string  | Identifier unique                    |
| status      | boolean | Validité de l'annonce                |
| date        | date    | Date de publication de l'annonce     |
| description | json    | Description de l'annonce             |
| location    | json    | Emplacement de l'annonce             |
| validity    | date    | Date de fin de validité de l'annonce |
| owner       | string  | Rédacteur de l'annonce               |

## Routes disponibles

### Lister les annonces

| Hyperliens                   | Méthode |
| ---------------------------- |:-------:|
| `http://localhost:3000/jobs` | GET     |

Les données seront de la forme:

```
[
    {
        "id": 1,
        "status": true,
        "owner": "mast3rinf0",
        "date": "21/6/2017 10:37:32",
        "title": "Test d'annonce",
        "description": {
            "content": "Description de l'annonce...",
            "tags": [
                "tag",
                "de",
                "l'annonce"
            ]
        },
        "location": {
            "name": "Nantes",
            "country": "France"
        },
        "validity": "25/8/2017"
    }, { ... }
]

```

### Récupérer un projet

| Hyperliens                           | Méthode |
| ------------------------------------ |:-------:|
| `http://localhost:3000/jobs/job/:id` | GET     |

L'*id* représente donc l'identifier unique de l'annonce. Un appel à cet hyperlien retournera une structure de la forme:

```
[
    {
        "id": 1,
        "status": true,
        "owner": "mast3rinf0",
        "date": "21/6/2017 10:37:32",
        "title": "Test d'annonce",
        "description": {
            "content": "Description de l'annonce...",
            "tags": [
                "tag",
                "de",
                "l'annonce"
            ]
        },
        "location": {
            "name": "Nantes",
            "country": "France"
        },
        "validity": "25/8/2017"
    }
]

```

### Éditer un projet

| Hyperliens                        | Méthode |
| --------------------------------- |:-------:|
| `http://localhost:3000/jobs/edit` | POST    |

Les données à fournir à cet hyperlien permettent de définir les données à modifier.

Par exemple, il est possible de modifier le statut d'une annonce via la structure suivante:

```
{
    "id": 1,
    "status": false
}
```

### Supprimer une annonce

| Hyperliens                          | Méthode |
| ----------------------------------- |:-------:|
| `http://localhost:3000/jobs/delete` | POST    |

Pour supprimer une annonce, il suffit de fournir à la requête de suppression la structure JSON suivante:

```
{
    "id": "ID_DE_L_ANNONCE"
}
```