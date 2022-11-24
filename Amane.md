# Amane

Amane est un outil de commande permettant de nettoyer le contenu d'une base de donnée facilement

Sur cette page vous trouverez les références pour **Amane** suivante:
- [Architecture](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Amane#architecture)
- [Configuration](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Amane#configuration)
- [Compile](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Amane#compile)

---
## Architecture

Amane is simply organised this way:

The folder of Amane, is the following:

```
/root/:
- Dockerfile -- For compilation purpuse
- config.json -- For env variables
- src/  -- Where you implement new commands
```


---
## Configuration

Vous avez la possibilité de configurer Amane pour le lancer sur un serveur spécifique. Pour cela, vous avez plusieurs options:
- Lancer l'outil avec le Dockerfile, en précisant le .env du serveur.
  - exemple: dev-config.env, postman-config.env
- Lancer l'outil en local en utilisant les options précisé dans [Compile](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Amane#compile), en modifiant le contenu du config.json pour le lancer sur le bon serveur

> Vous pouvez trouver un exemple du config.json ci dessous:
```json
{
    "Mode": {
        "launchMode": "DEV",
        "launchSecurity": true,
        "message": "Launching the clean of the DB on every collection and databases of the DEV mongoDB"
    },
    "MandatoryEnvVars": [
        "$RVkey",
        "$RVkey",
    ],
    "VariableToSetOptionally": {
        "$RVkey": "Value",
        "$RVkey": "Value",
    }
}
```

> Descriptions des right Values:
```
RVkey:
Definition: Une variable d'environnement utilisé par le serveur
Type: string
**Possible Values**:
- DB_CLIENT
- DB_PASSWORD
- DB_MELCHIOR
- DB_CASPER
- DB_CASPER_02
- DB_BALTHASAR
- DB_URI
- PING_URI
```


---
## Compile

Pour utiliser Amane, vous devez vous rendre dans le dossier **Tools/Amane**.

Depuis cette racine, vous pouvez lancer les commandes suivantes pour utiliser Amane

> Pour lancer Amane en local **sans** utiliser le Dockerfile:
```sh
python3 src/Amane.py --force
python3 src/Amane.py --force-now
```

> Description des options:
```
--force:
- Lance Amane en local en configurant l'env avec le config.json.

--force-now:
- Lance Amane en local en configurant l'env avec le config.json.
- Performe un clean instantané de la DB précisé dans le config.json.
```
