# Messageries

| Nom         | Type    | Description                    |
| ----------- |:-------:| ------------------------------ |
| **id**      | string  | Identifier unique              |
| status      | boolean | Validité du message            |
| date        | date    | Date de publication du message |
| data        | json    | Description du message         |
| owner       | string  | Propriétaire du message        |

## Routes disponibles

### Lister les messages

| Hyperliens                        | Méthode |
| --------------------------------- |:-------:|
| `http://localhost:3000/inbox/:id` | GET     |

L'*id* représente donc l'identifier unique de l'utilisateur pour lequel on souhaite consulter les messages. Les données seront de la forme:

```
[
    {
        "id": 1,
        "owner": "mast3rinf0",
        "status": false,
        "date": "21/6/2017 10:58:20",
        "data": {
            "title": "Bienvenue sur AlinUA",
            "content": "Voici le message de bienvenue d'Alinua"
        }
    }, { ... }
]
```

### Supprimer un message

| Hyperliens                           | Méthode |
| ------------------------------------ |:-------:|
| `http://localhost:3000/inbox/delete` | POST    |

L'utilisateur a la possibilité de supprimer un message. Pour se faire, il suffit d'envoyer le JSON suivant avec la requête de suppression:

```
{
    "id": "ID_DU_MESSAGE"
}
```
