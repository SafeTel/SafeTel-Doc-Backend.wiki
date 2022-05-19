# Data Models: Embedded.Token

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Reset Embedded Token Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded.Token#reset-embedded-token-protocol)

---

## Reset Embedded Token Protocol

### ResetEmbeddedTokenProtocol.Response

> Format:
```JSON
{
	"token": "$RVtoken"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token embedded JWT
Type: string
```

> Example:
```JSON
{
	"token": "JWT here"
}
```