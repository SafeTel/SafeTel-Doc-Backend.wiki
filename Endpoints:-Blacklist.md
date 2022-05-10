# Endpoints: Account.Lists.Blacklist

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Blacklist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Blacklist#get-blacklist)
- [Add to Blacklist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Blacklist#add-to-blacklist)
- [Delete from Blacklist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Blacklist#delete-from-blacklist)

---

## Get Blacklist

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Réccupère la Blacklist de l'utilisateur authentifié

Ces numéros sont bloqués par défaut pour l'utilisateur

> HTTP Endpoint:
```
GET: /account/lists/blacklist
```

> Query:
```
Token:
Name: token
Example: /account/lists/blacklist?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

> Reference:
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)

---

## Add to Blacklist

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Rajoute un numéro à la Blacklist de l'utilisateur authentifié

Ce numéro sera alors bloqué pour l'utilisateur

> HTTP Endpoint:
```
POST: /account/lists/blacklist
```

Body:
```
Format: JSON
Data Model: ListProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

> Reference:
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)

---

## Delete from Blacklist

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Enlève un numéro à la Blacklist de l'utilisateur authentifié

Cet utilisateur ne sera alors plus bloqué pour l'utilisateur

> HTTP Endpoint:
```
DELETE: /account/lists/blacklist
```

Body:
```
Format: JSON
Data Model: ListProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

> Reference:
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)
