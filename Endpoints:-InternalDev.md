
# Endpoints: Engine

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Health Check](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-InternalDev#health-check)

---

## Health Check

> Requirement(s):
- Avoir un compte Admin ou Dev
- Avoir le token JWT

> Description:

Renvoie des informations sur le status Software & Environement de Magi

> HTTP Endpoint:
```
POST: /internaldev/healthCheck
```

> Query:
```
Token:
Name: token
Example: /internaldev/healthCheck?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: HealthCheck.Response
```

> Reference:
- [Data Models: Healtch Check Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-InternalDev#health-check-protocol)
