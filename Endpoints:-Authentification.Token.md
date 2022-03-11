# Endpoints: Authentification

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Check Token]()
- [Reset Token]()

---

## Check Token

Description: Défini la validité d'un token

HTTP Endpoint:
```
GET: /auth/check-token
```

Query:
```
Token:
Name: token
Example: /auth/check-token?token=
```

HTTP response if successful:
```
Format: JSON
Data Model: TokenCheckProtocol.Response
```

Reference:
- [Data Models: Token Check Protocol]()

---

## Reset Token

Description: Obtenir un nouveau JWT

HTTP Endpoint:
```
POST: /auth/reset-token
```

Query:
```
Token:
Name: token
Example: /auth/reset-token?token=
```

HTTP response if successful:
```
Format: JSON
Data Model: TokenResetProtocol.Response
```

Reference:
- [Data Models: Token Rset Protocol]()
