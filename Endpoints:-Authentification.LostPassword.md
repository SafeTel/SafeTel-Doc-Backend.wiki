# Endpoints: Account.Info

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Reset Password](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Authentification.LostPassword#reset-password)
- [Update Lost Password](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Authentification.LostPassword#update-lost-password)

---
## Reset Password

Description: Permets de modifier le mot de passe du compte via à un mail envoyé à l'utilisateur.

HTTP Endpoint:
```
PATCH: /auth/lost-password/reset-password
```

Body:
```
Format: JSON
Data Model: ResetPasswordProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: ResetPasswordProtocol.Response
```

Reference:
- [Data Models: Reset Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Authentification.LostPassword#reset-password-protocol)

---
## Update Lost Password

Description: Permets de modifier un mot de passe perdu.

**WARNING:** Le JWT réccupéré via le lien dans l'adresse mail est à usage unique.

HTTP Endpoint:
```
PATCH: /auth/lost-password/update-password
```

Body:
```
Format: JSON
Data Model: UpdateLostPasswordProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: UpdateLostPasswordProtocol.Response
```

Reference:
- [Data Models: Update Lost Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Authentification.LostPassword#update-lost-password-protocol)
