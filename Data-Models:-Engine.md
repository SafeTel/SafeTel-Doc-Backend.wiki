# Data Models: Authentification

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Evaluate Number]()

---
## Evaluate Number

### EvaluateNumber.Request

Format:
```JSON
{
	"token": "$RVtoken",
	"number": "$RVnumber"
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT
Type: string

RVnumber:
Definition: Number to verify
Type: string
```

Example:
```JSON
{
	"token": "2345678901",
	"number": "Nakano's Penthouse Number"
}
```

### EvaluateNumber.Response

Format:
```JSON
{
	"block": $RVblock
}
```

Description des Right Values:
```
RVblock:
Definition: Status of block
Type: boolean
```

Example:
```JSON
{
	"block": true
}
```
