# Data Models: Authentification.Token

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Token Check Protocol]()
- [Token Reset Protocol]()

---

## Token Check Protocol

### TokenCheckProtocol.Response

Format:
```JSON
{
	"validity": $RVvalidity
}
```

Description des Right Values:
```
RVvalidity:
Definition: Validity of the JWT sent
Type: boolean
```

Example:
```JSON
{
	"validity": true
}
```

---
## Token Reset Protocol

### TokenResetProtocol.Response

Format:
```JSON
{
	"token": "$RVtoken"
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT
Type: string
```

Example:
```JSON
{
	"token": "JWT here"
}
```