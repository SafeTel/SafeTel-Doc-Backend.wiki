# Data Models: Embedded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Claim Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded.Link#claum-box-protocol)

---
## Claum Box Protocol

### ClaumBoxProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "boxid": "$RVboxid"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVboxid:
Definition: Box ID
Type: string
```

> Example:
```JSON
{
    "token": "myprofjustsaidthatvariablesinitialisationdoesntmatterkek",
    "boxid": "thisissomeboxiddoyouwannafight"
}
```

### ClaumBoxProtocol.Response

> Format:
```JSON
{
	"linked": $RVlinked
}
```

> Description des Right Values:
```
RVlinked:
Definition: Link status
Type: boolean
```

> Example:
```JSON
{
	"linked": true
}
```
