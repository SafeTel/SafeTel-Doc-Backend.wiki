# Endpoints: Account.Lists.Whitelist

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Whitelist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Whitelist#get-whitelist)
- [Add to Whitelist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Whitelist#add-to-whitelist)
- [Delete from Whitelist](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Whitelist#delete-from-whitelist)

---

## Get Whitelist

Description: Réccupère la Whitelist de l'utilisateur authentifié

HTTP Endpoint:
```
GET: /account/lists/whitelist
```

Query:
```
Token:
Name: token
Example: /account/lists/Whitelist?token=
```

HTTP response if successful:
```
Format: JSON
Data Model: ListProtocol.Response
```

Reference:
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)

---

## Add to Whitelist

Description: Rajoute un numéro à la Whitelist de l'utilisateur authentifié

HTTP Endpoint:
```
POST: /account/lists/whitelist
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
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)

---

## Delete from Whitelist

Description: Enlève un numéro à la Whitelist de l'utilisateur authentifié

HTTP Endpoint:
```
DELETE: /account/lists/whitelist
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
- [Data Models: List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)
