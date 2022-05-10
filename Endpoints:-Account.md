# Endpoints: Account

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Delete Account](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Account#delete-account)

---

## Delete Account

> Requirement(s):

**Requirement:** Avoir un compte et en avoir le token JWT

> Description:

Supprime le compte de l'utilisateur authentifié

La délétion d'un compte comprends:
- User
- Whitelist
- Blacklist
- History
- Boxes

> HTTP Endpoint:
```
DELETE: /account/delete
```

> Body:
```
Format: JSON
Data Model: DeleteAccountProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: DeleteAccountProtocol.Response
```

> Reference:
- [Data Models: Delete Account Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account#delete-account-protocol)
