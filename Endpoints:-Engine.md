
# Endpoints: Engine

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Evaluate Number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Engine#evaluate-number)

---

## Evaluate Number

Description: Evalue le blocage du numéro demandé

HTTP Endpoint:
```
POST: /engine/evaluate-number
```

Body:
```
Format: JSON
Data Model: EvaluateNumberProtocol.Request
```

HTTP response if successful:
```
Format: JSON
Data Model: EvaluateNumberProtocol.Response
```

Reference:
- [Evaluate Number Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#evaluate-number-protocol)
