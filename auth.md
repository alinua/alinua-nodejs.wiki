# Authentification

L'authentification d'AlinUA est assurée par LinkedIn, il est nécessaire de posséder une clé privée pour commencer à utiliser cette application.

Assurez-vous de remplir les conditions requises par LinkedIn et ensuite, modifiez le fichier `config.js` présent dans le dossier `routes`.

```
config.secret_key = "RocketToTheMoon";
```

## Routes disponibles

### Utilisation de l'API LinkedIn

| Hyperliens                             | Méthode |
| -------------------------------------- |:-------:|
| `http://localhost:3000/auth/linkedin`  | POST    |

### Utilisation du mode Debug

| Hyperliens                         | Méthode |
| ---------------------------------- |:-------:|
| `http://localhost:3000/auth/debug` | POST    |

L'authentification par le mode debug permet de travailler rapidement sans devoir utiliser l'API Linkedin pour chaque tests. Pour l'utiliser, il suffit de renseigner l'utilisateur à utiliser dans le fichier `auth.js` du dossier `routes`.

```
var id = "mast3rinf0";
```


