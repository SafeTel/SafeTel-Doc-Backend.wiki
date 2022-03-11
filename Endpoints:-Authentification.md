# Endpoints: Authentification

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Register](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification#register)
- [Login](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification#login)

---

## Register

Description: Enregistre un compte

HTTP Endpoint:
```
POST: /auth/register
```

Body:
```
Format: JSON
Data Model: RegisterProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: RegisterProtocol.Response
```

Reference:
- [Data Models: Register Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#register-protocol)

---

## Login

Description: Obtenir un JWT (token) à partir de données

HTTP Endpoint:
```
POST: /auth/login
```

Body:
```
Format: JSON
Data Model: LoginProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: LoginProtocol.Response
```

Reference:
- [Data Models: Login Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#login-protocol)
