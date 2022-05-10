# Endpoints: Embedded.Link

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Claim Box](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-Embedded.Link#claim-box)

---
## Claim Box

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir accès au Box ID de la Box

> Description:

Permets à un utilisateur de lier une Box grâce à son Box ID

**WARNING:** Cette opération ne peut être effectuée une seule et unique fois par Box

> HTTP Endpoint:
```
POST: /embedded/link/claim-box
```

> Body:
```
Format: JSON
Data Model: ClaimBox.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ClaimBox.Response
```

> Reference:
- [Data Models: Claim Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded.Link#claum-box-protocol)
