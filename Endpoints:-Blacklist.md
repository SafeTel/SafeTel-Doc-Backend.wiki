# Endpoints: Account.Lists.Blacklist

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Blacklist]()
- [Add to Blacklist]()
- [Delete from Blacklist]()

---

## Get Blacklist

Description: Réccupère la Blacklist de l'utilisateur authentifié

HTTP Endpoint:
```
GET: /account/lists/blacklist
```

Query:
```
Token:
Name: token
Example: /account/lists/blacklist?token=
```

HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

Reference:
- [Data Models: List Protocol]()

---

## Add to Blacklist

Description: Rajoute un numéro à la Blacklist de l'utilisateur authentifié

HTTP Endpoint:
```
POST: /account/lists/blacklist
```

Body:
```
Format: JSON
Data Model: ListProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

Reference:
- [Data Models: List Protocol]()

---

## Delete from Blacklist

Description: Enlève un numéro à la Blacklist de l'utilisateur authentifié

HTTP Endpoint:
```
DELETE: /account/lists/blacklist
```

Body:
```
Format: JSON
Data Model: ListProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

Reference:
- [Data Models: List Protocol]()
