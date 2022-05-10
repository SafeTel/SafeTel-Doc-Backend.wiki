# Data Models: Authentification.Token

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Token Check Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification.Token#token-check-protocol)
- [Token Reset Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification.Token#token-reset-protocol)

---

## Token Check Protocol

### TokenCheckProtocol.Response

> Format:
```JSON
{
	"validity": $RVvalidity
}
```

> Description des Right Values:
```
RVvalidity:
Definition: Validity of the JWT sent
Type: boolean
```

> Example:
```JSON
{
	"validity": true
}
```

---
## Token Reset Protocol

### TokenResetProtocol.Response

> Format:
```JSON
{
	"token": "$RVtoken"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string
```

> Example:
```JSON
{
	"token": "JWT here"
}
```