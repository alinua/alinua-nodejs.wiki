# Utilisateurs

| Nom      | Type    | Description                                  |
| -------- |:-------:| -------------------------------------------- |
| **id**   | string  | Identifier unique                            |
| status   | boolean | Validité de l'utilisateur                    |
| register | date    | Date d'inscription sur AlinUA                |
| profile  | string  | Données provenant de LinkedIn au format JSON |

## Routes disponibles

### Lister les utilisateurs

| Hyperliens                    | Méthode |
| ----------------------------- |:-------:|
| `http://localhost:3000/users` | GET     |

Les données seront de la forme:

```
[
    {
        "id": "mast3rinf0",
        "status": true,
        "register": "2017/05/20 10:52:30",
        "profile": {
            "id": "mast3rinf0",
            "firstName": "John",
            "lastName": "Dowee",
            "emailAddress": "john.doe@alinua.com",
            "headline": "--", ...
        }
    }, { ... }
]
```

### Récupérer un utilisateur

| Hyperliens                             | Méthode |
| -------------------------------------- |:-------:|
| `http://localhost:3000/users/user/:id` | GET     |

L'*id* représente donc l'identifier unique de l'utilisateur. Un appel à cet hyperlien retournera une structure de la forme:

```
{
    "id": "mast3rinf0",
    "status": true,
    "register": "2017/05/20 10:52:30",
    "profile": {
        "id": "mast3rinf0",
        "firstName": "John",
        "lastName": "Dowee",
        "emailAddress": "john.doe@alinua.com",
        "headline": "--", ...
    }
}
```

### Éditer un utilisateur

| Hyperliens                         | Méthode |
| ---------------------------------- |:-------:|
| `http://localhost:3000/users/edit` | POST    |

Les données à fournir à cet hyperlien permettent de définir les données à modifier.

Par exemple, il est possible de modifier le statut d'un utilisateur via la structure suivante:

```
{
    "id": "mast3rinf0",
    "status": false
}
```