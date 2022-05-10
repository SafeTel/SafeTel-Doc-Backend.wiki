# Data Models: Embedded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Login Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#login-box-protocol)
- [Box Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#box-infos-protocol)
- [Update Activity Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#update-activity-protocol)
- [Update Severity Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#update-severity-protocol)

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

---
## Box Infos Protocol

### BoxInfosProtocol.Response

> Format:
```JSON
{
    "Boxes": [
        {
	    "boxid": "$RVboxid",
	    "activity": $RVactivity,
	    "severity": "$RVseverity"
        }
    ]
}
```

> Description des Right Values:
```
RVboxid:
Definition: Box ID
Type: string

RVactivity:
Definition: Activity Status
Type: boolean

RVseverity:
Definition: Severity Mode
Type: string
```

> Example:
```JSON
{
    "Boxes": [
        {
            "boxid": "11acbe5c-79d6-4117-b64f-f3a114ca8812",
            "activity": true,
            "severity": "Normal"
        }
    ]
}
```

---
## Update Activity Protocol

### UpdateActivity.Request

> Format:
```JSON
{
	"token": "$RVtoken",
	"boxid": "$RVboxid",
	"activity": $RVactivity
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

RVactivity:
Definition: Activity Status
Type: boolean
```

> Example:
```JSON
{
	"token": "sleepy jwt",
	"boxid": "1234567890",
	"activity": true
}
```

### UpdateActivity.Response

> Format:
```JSON
{
	"updated": $RVupdated
}
```

> Description des Right Values:
```
RVupdated:
Definition: Update Status
Type: boolean
```

> Example:
```JSON
{
	"updated": true
}
```

---
## Update Severity Protocol

### UpdateSeverity.Request

> Format:
```JSON
{
	"token": "$RVtoken",
	"boxid": "$RVboxid",
	"severity": "$RVseverity"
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

RVseverity:
Definition: Severity Status
Values: None / Blacklist / Normal / High / Max
Type: string
```

> Example:
```JSON
{
	"token": "the eip is the worst work experience i ever had, like really",
	"boxid": "1234567890",
	"severity": "normal"
}
```

### UpdateSeverity.Response

> Format:
```JSON
{
	"updated": $RVupdated
}
```

> Description des Right Values:
```
RVupdated:
Definition: Update Status
Type: boolean
```

> Example:
```JSON
{
	"updated": true
}
```