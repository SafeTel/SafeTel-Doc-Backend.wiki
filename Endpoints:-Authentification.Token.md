# Endpoints: Authentification.Token

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Check Token](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification.Token#check-token)
- [Reset Token](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification.Token#reset-token)

---

## Check Token

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Définit la validité d'un token JWT

Cette verification est uniquement un indicateur

> HTTP Endpoint:
```
GET: /auth/token/check-token
```

> Query:
```
Token:
Name: token
Example: /auth/token/check-token?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: TokenCheckProtocol.Response
```

> Reference:
- [Data Models: Token Check Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification.Token#token-check-protocol)

---

## Reset Token

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Permets d'obtenir un nouveau token JWT

Ce nouveu token JWT a une expiration qui a été réinitialisé

> HTTP Endpoint:
```
GET: /auth/token/reset-token
```

> Query:
```
Token:
Name: token
Example: /auth/token/reset-token?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: TokenResetProtocol.Response
```

> Reference:
- [Data Models: Token Rset Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification.Token#token-reset-protocol)
