
# Endpoints: Engine

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Verify Number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Engine#verify-number)

---

## Verify Number

Description: Verifie un numéro et donne le status de blocage

HTTP Endpoint:
```
POST: /engine/verify-number
```

Body:
```
Format: JSON
Data Model: VerifyNumberProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: VerifyNumberProtocol.Response
```

Reference:
- [Verify Number Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#verify-number-protocol)
