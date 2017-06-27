# Authentification

> Il est déconseillé d'utiliser les routes suivantes par un outil externe à alinua-nodejs dans le cas où vous ne savez pas ce que vous faites. Vous voilà prévenu.

L'authentification d'AlinUA est assurée par LinkedIn, il est nécessaire de posséder une clé privée pour commencer à utiliser cette application.

Assurez-vous de remplir les conditions requises par LinkedIn et ensuite, modifiez le fichier `config.js` présent dans le dossier `routes`.

```
config.secret_key = "RocketToTheMoon";
```

Plus d'explication sur l'authentification LinkedIn sur https://developer.linkedin.com/docs/oauth2

## Routes disponibles

### Utilisation de l'API LinkedIn

| Hyperliens                             | Méthode |
| -------------------------------------- |:-------:|
| `http://localhost:3000/auth/linkedin`  | POST    |

[alinua-frontend](https://github.com/alinua/alinua-frontend) utilise le module Satellizer pour permettre facilement l'authentification via OAuth2. 

Cet hyperlien à besoin des données suivantes dans la requête POST pour assurer l'authentification:

```
{
    "code": CODE_FROM_LINKEDIN,
    "client_id": CLIENT_ID_FROM_LINKEDIN,
    "redirect_uri": "http://localhost/alinua"
}
```

### Utilisation du mode Debug

| Hyperliens                         | Méthode |
| ---------------------------------- |:-------:|
| `http://localhost:3000/auth/debug` | POST    |

L'authentification par le mode debug permet de travailler rapidement sans devoir utiliser l'API Linkedin pour chaque tests. Pour l'utiliser, il suffit de renseigner l'utilisateur à utiliser dans le fichier `auth.js` du dossier `routes`.

```
var id = "mast3rinf0";
```


