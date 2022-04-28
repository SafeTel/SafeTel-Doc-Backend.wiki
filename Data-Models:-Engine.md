# Data Models: Authentification

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Evaluate Number Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#evaluate-number-protocol)

---
## Evaluate Number Protocol

### EvaluateNumberProtocol.Request

Format:
```JSON
{
	"token": "$RVtoken",
	"boxid": "$RVboxid",
	"number": "$RVnumber"
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT
Type: string

RVboxid:
Definition: Box ID
Type: string

RVnumber:
Definition: Number to verify
Type: string
```

Example:
```JSON
{
	"token": "2345678901",
	"boxid": "1234567890",
	"number": "Nakano's Penthouse Number"
}
```

### EvaluateNumberProtocol.Response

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
