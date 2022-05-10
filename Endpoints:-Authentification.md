# Endpoints: Authentification

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Register](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification#register)
- [Login](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification#login)

---

## Register

> Description:

Enregistre un compte avec diverses informations, et permets d'obtenir un token JWT

Chaque compte a les informations suivantes à ça création:
- Blacklist
- Whitelist
- History
- Boxes

> HTTP Endpoint:
```
POST: /auth/register
```

> Body:
```
Format: JSON
Data Model: RegisterProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: RegisterProtocol.Response
```

> Reference:
- [Data Models: Register Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#register-protocol)

---

## Login

> Requirement(s):
- Avoir un compte

> Description:

Obtenir un token JWT à partir d'un email et d'un mot de passe, d'un compte existant

> HTTP Endpoint:
```
POST: /auth/login
```

> Body:
```
Format: JSON
Data Model: LoginProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: LoginProtocol.Response
```

> Reference:
- [Data Models: Login Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#login-protocol)
