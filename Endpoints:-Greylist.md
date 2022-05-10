# Endpoints: Account.Lists.Greylist

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Greylist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Greylist#get-greylist)

---

## Get Greylist

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Réccupère la Greylist de l'utilisateur authentifié

La Greylist comprends la Blacklist et la Whitelist

> HTTP Endpoint:
```
GET: /account/lists/greylist
```

> Query:
```
Token:
Name: token
Example: /account/lists/Greylist?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: GreylistProtocol.Response
```

> Reference:
- [Data Models: Greylist Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#greylist-protocol)