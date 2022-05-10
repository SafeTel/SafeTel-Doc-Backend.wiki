# Data Models: Account.Lists

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [List Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#list-protocol)
- [Greylist Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#greylist-protocol)
- [History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history)
- [Histoy Get Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-get-protocol)
- [History Addition Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-addition-protocol)
- [History Deletion Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-deletion-protocol)

---

## List Protocol

### ListProtocol.Request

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
Definition: tokne JWT
Type: string

RVnumber:
Definition: Phone number
Type: string
```

> Example:
```JSON
{
    "token": "place a jwt here",
    "number": "00 00 00 00 00"
}
```

### ListProtocol.Response

> Format:
```JSON
{
    "Blacklist": $RVBlacklist
}
```
```JSON
{
    "Whitelist": $RVWhitelist
}
```

> Description des Right Values:
```
RVBlacklist:
Definition: Blacklist of the authenticated user
Type: List<string>

RVWhitelist:
Definition: Whitelist of the authenticated user
Type: List<string>
```

> Example:
```JSON
{
    "Blacklist": [
        "00 00 00 10 00",
        "10 00 00 00 10",
        "00 10 11 00 10"
    ]
}
```
```JSON
{
	"Whitelist": [
        "00 10 10 11 00",
        "10 00 11 01 01",
        "11 10 01 00 10"
    ]
}
```

---
## Greylist Protocol

### GreylistProtocol.Response

> Format:
```JSON
{
    "Blacklist": $RVBlacklist,
    "Whitelist": $RVWhitelist
}
```

> Description des Right Values:
```
RVBlacklist:
Definition: Blacklist of the authenticated user
Type: List<string>

RVWhitelist:
Definition: Whitelist of the authenticated user
Type: List<string>
```

> Example:
```JSON
{
    "Blacklist": [
        "00 00 00 10 00",
        "10 00 00 00 10",
        "00 10 11 00 10"
    ],
    "Whitelist": [
        "00 10 10 11 00",
        "10 00 11 01 01",
        "11 10 01 00 10"
    ]
}
```

---
## History

/!\ **Cette catégorie modèle est là a des fin de compréhension et non d'Infrastructure** /!\

### HistoryCall

> Format:
```JSON
{
    "number": "$RVnumber",
    "status": "$RVstatus",
    "time": $RVtime
}
```

> Description des Right Values:
```
RVnumber:
Definition: Number of the history call
Type: string

RVstatus:
Definition: Status of the history call
Possible values: Missed, Received, Blocked, Outgoing
Type: string

RVtime:
Definition: Time of the history call
Type: int
```

> Example:
```JSON
{
    "number": "00 00 00 00 00",
    "status": "Blocked",
    "time": 123456
}
```

---
## History Get Protocol

### HistoryGet Protocol.Response

> Format:
```JSON
{
    "History": $RVHistory
}
```

> Description des Right Values:
```
RVHistory:
Definition: History of the authenticated user
Type: List<HistoryCall>
```

> Example:
```JSON
{
    "History": [{
        "number": "00 00 00 00 00",
        "status": "Blocked",
        "time": 23456
    }, {
        "number": "00 00 00 00 00",
        "status": "Blocked",
        "time": 345678
    }, {
        "number": "00 00 00 00 00",
        "status": "Blocked",
        "time": 567823
    }]
}
```

---
## History Addition Protocol

### HistoryAdditionProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "HistoryCall": $RVHistoryCall
}
```

> Description des Right Values:
```
RVtoken:
Definition: tokne JWT
Type: string

RVHistoryCall:
Definition: History call to add
Type: History Call
```

> Example:
```JSON
{
    "token": "place a JWT here",
    "HistoryCall": {
        "number": "00 00 00 00 00",
        "status": "Blocked",
        "time": 123456
    }
}
```

---
## History Deletion Protocol

### HistoryDeletionProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "number": "$RVnumber",
    "time": $RVtime
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVnumber:
Definition: Number of the History Call to delete from the History
Type: string

RVtime:
Definition: Time of the History Call to delete from the History
Type: int
```

> Example:
```JSON
{
    "token": "place a JWT here",
    "number": "00 00 00 00 00",
    "time": 345678
}
```
