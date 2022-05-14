# Data Models: Embedded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Login Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#login-box-protocol)
- [Reverse Evaluation Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#reverse-evaluation-protocol)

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
Type: string
```

> Example:
```JSON
{
	"token": "oh god look it's a token"
}
```

---
## Reverse Evaluation Protocol

### ReverseEvaluationProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "boxid": "$RVboxid",
    "number": "$RVnumber"
}
```

> Description des Right Values:
```
RVboxid:
Definition: JWT token
Type: string

RVboxid:
Definition: Box ID
Type: string

RVnumber:
Definition: Phone number
Type: string
```

> Example:
```JSON
{
    "token": "HJgeazljugezdocexamplesafetel",
    "boxid": "kusfhqdk",
    "number": "1234567890"
}
```

### ReverseEvaluationProtocol.Response

> Format:
```JSON
{
	"updated": "$RVupdated"
}
```

> Description des Right Values:
```
RVupdated:
Definition: Status of the update
Type: boolean
```

> Example:
```JSON
{
	"updated": true
}
```