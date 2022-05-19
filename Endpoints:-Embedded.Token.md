# Endpoints: Embedded.Token

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Reset Embedded Token](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded.Token#reset-embedded-token)

---

## Reset Embedded Token

> Requirement(s):
- Avoir un compte
- Avoir un boitier lié un compte
- Avoir le token JWT

> Description:

Permets d'obtenir un nouveau token JWT

Ce nouveu token JWT a une expiration qui a été réinitialisé

> HTTP Endpoint:
```
GET: /embedded/token/reset-embedded-token
```

> Query:
```
Token:
Name: token
Example: /embedded/token/reset-embedded-token?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: TokenEmbeddedResetProtocol.Response
```

> Reference:
- [Data Model: Token Embedded Reset Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded.Token#reset-embedded-token-protocol)
