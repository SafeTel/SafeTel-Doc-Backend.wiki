# Data Models: Authentification

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Tellows Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#tellows-protocol)

---
## Tellows Protocol

### TellowsProtocol.Request

Format:
```JSON
{
	"magicnumber": $RVmagicnumber,
	"number": "$RVnumber"
}
```

Description des Right Values:
```
RVmagicnumber:
Definition: 42
Type: int

RVnumber:
Definition: Number to verify
Type: string
```

Example:
```JSON
{
	"magicnumber": 42,
	"number": "00 00 00 00 00"
}
```

### TellowsProtocol.Response

Format:
```JSON
{
	"validity": $RVvalidity
}
```

Description des Right Values:
```
RVvalidity:
Definition: Validity of the given number
Type: boolean
```

Example:
```JSON
{
	"validity": true
}
```
