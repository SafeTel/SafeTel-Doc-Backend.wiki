# Endpoints: Account.Lists.Greylist

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Greylist]()

---

## Get Greylist

Description: Réccupère la Greylist de l'utilisateur authentifié

HTTP Endpoint:
```
GET: /account/lists/greylist
```

Query:
```
Token:
Name: token
Example: /account/lists/Greylist?token=
```

HTTP response if successful:
```
Format: JSON
Data Model: GreylistProtocol.Response
```

Reference:
- [Data Models: Greylist Protocol]()