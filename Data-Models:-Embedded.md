# Data Models: Embedded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Login Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#login-box-protocol)

---
## Login Box Protocol

### LoginBoxProtocol.Request

> Format:
```JSON
{
    "boxid": "$RVboxid"
}
```

> Description des Right Values:
```
RVboxid:
Definition: Box ID
Type: string
```

> Example:
```JSON
{
    "boxid": "11acbe5c-docexample-f3a114ca8812"
}
```

### LoginBoxProtocol.Response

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
Type: boolean
```

> Example:
```JSON
{
	"token": "oh god look it's a token"
}
```
