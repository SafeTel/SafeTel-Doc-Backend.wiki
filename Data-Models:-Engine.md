# Data Models: Engine

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Verify Number Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#verify-number-protocol)
- [Evaluate Call Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#evaluate-call-protocol)
- [Reported Count Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#reported-count-protocol)

---
## Verify Number Protocol

### VerifyNumberProtocol.Request

> Format:
```JSON
{
	"token": "$RVtoken",
	"number": "$RVnumber"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVnumber:
Definition: Number to verify
Type: string
```

> Example:
```JSON
{
	"token": "2345678901",
	"number": "Nakano's Penthouse Number"
}
```

### VerifyNumberProtocol.Response

> Format:
```JSON
{
	"block": $RVblock
}
```

> Description des Right Values:
```
RVblock:
Definition: Status of block
Type: boolean
```

> Example:
```JSON
{
	"block": true
}
```

---
## Evaluate Call Protocol

### EvaluateCallProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "report": $RVreport,
    "Call": {
    	"number": "$RVnumber",
        "status": "$RVstatus",
        "time": $RVtime
    }
}
```

> Description des Right Values:
```
RVtoken:
Definition: JWT
Type: string

RVreport:
Definition: User's decision for report
Type: bool

RVnumber:
Definition: Number to verify
Type: string

RVstatus:
Definition: Status of the call
Values: Missed, Received, Blocked, Outgoing
Type: string

RVtime:
Definition: Timestamp of the start of the call
Type: int
```

> Example:
```JSON
{
    "token": "does anyone saw my jwt ?",
    "report": true,
    "Call": {
    	"number": "000000000000",
        "status": "received",
        "time": 12345678
    }
}
```

### EvaluateCallProtocol.Response

> Format:
```JSON
{
	"message": $RVmessage
}
```

> Description des Right Values:
```
RVmessage:
Definition: Status of the evaluation
Type: string
```

> Example:
```JSON
{
	"message": "OK"
}
```

---
## Reported Count Protocol

### ReportedCountProtocol.Response

> Format:
```JSON
{
	"count": $RVcount
}
```

> Description des Right Values:
```
RVcount:
Definition: Number of reported number
Type: int
```

> Example:
```JSON
{
	"count": 42
}
```
