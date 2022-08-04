# Data Models: Embedded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Login Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#login-box-protocol)
- [Reverse Evaluation Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#reverse-evaluation-protocol)
- [Report Error Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#report-error-protocol)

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
    "number": "$RVnumber"
}
```

> Description des Right Values:
```
RVboxid:
Definition: JWT token
Type: string

RVnumber:
Definition: Phone number
Type: string
```

> Example:
```JSON
{
    "token": "HJgeazljugezdocexamplesafetel",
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

---
## Report Error Protocol

### ReportErrorProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "Error": {
        "trace": "$RVtrace",
        "ts": $RVts,
        "message":  "$RVmessage",
        "type":  "$RVtype"
    }
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVtrace:
Definition: python error trace
Type: string

RVts:
Definition: timestamp
Type: int

RVmessage:
Definition: message
Type: string

RVtype:
Definition: type
Type: string
```

> Example:
```JSON
{
    "token": "ewhquewqdocofficalJWTewqkiu",
    "Error": {
        "trace": "File test.py, line 76...",
        "ts": 123456789,
        "message":  "-202",
        "type":  "OSError"
    }
}
```

### ReportErrorProtocol.Response

> Format:
```JSON
{
	"received": "$RVreceived"
}
```

> Description des Right Values:
```
RVreceived:
Definition: Status of the logging
Type: boolean
```

> Example:
```JSON
{
	"received": true
}
```