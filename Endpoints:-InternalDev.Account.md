
# Endpoints: InternalDev.Account

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Claim API Key](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-InternalDev.Account#claim-api-key)
- [Register](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-InternalDev.Account#register)

---

## Claim API Key

> Requirement(s):
- Etre certifié en tant que contributeur

> Description:

Effectue une demande d'Api Key

**/!\ WARNING /!\:** Une seule API key est disponible par IP et contributeur.

> HTTP Endpoint:
```
POST: /internaldev/account/claimApiKey
```

> Body:
```
Format: JSON
Data Model: ClaimAPIKeyProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ClaimAPIKeyProtocol.Response
```

> Reference:
- [Data Models: ClaimAPIKeyProtocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-InternalDev.Account#claim-api-key-protocol)

---

## Register

> Requirement(s):
- Avoir une Api Key

> Description:

Crée un utilisateur Admin ou Dev

> HTTP Endpoint:
```
POST: /internaldev/account/register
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
- [Data Models: RegisterProtocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-InternalDev.Account#register-protocol)
