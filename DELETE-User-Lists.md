# Resume of DELETE User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Delete an history call](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#delete-an-history-call)
- [UN-WhiteList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#un-whitelist-a-number)
- [UN-BlackList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#un-blacklist-a-number)

## Delete an history call

Desciption: Retire un appel entrant ou sortant de l'hsitorique, et retourne l'historique pour un utilisateur donné.

HTTP Request pour retirer un appel de l'historique:
```
/user/history
```

Body:
```
Format: JSON
Definition: Information about the user, and number to remove from the history
```

Body example:
```JSON
{
    "token": "$RVtoken",
    "number": "$RVnumber",
    "time": "$RVtime"
}
```

Body details:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true

RVnumber:
Definition: number to WhiteList
Type: string
Required: true

RVtime:
Definition: Unix timestamp of the call
Type: Unix timestamp
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: List Object of HistoryCall
```

[Definition of HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#historycall)

HTTP response example:
```JSON
{
    "History": [
        {
            "number": "01 00 00 00 00",
            "origin": "IN",
            "time": 1622399355
        },
        {
            "number": "02 00 00 00 00",
            "origin": "OUT",
            "time": 1622319955
        }
    ]
}
```

## UN-WhiteList a number

Desciption: **UN-Whitelist** un numéro pour un utilisateur donné.

HTTP Request pour UN-WhiteList un numéro:
```
/user/whitelist
```

Body:
```
Format: JSON
Definition: Information about the user, and number to WhileList
```

Body example:
```JSON
{
    "token": "$RVtoken",
    "number": "$RVnumber"
}
```

Body details:
```
RVuserId:
Definition: token given on connection
Type: string
Required: true

RVnumber:
Definition: number to WhiteList
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: Control List
```

[Definition of Control List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

HTTP response example:
```JSON
{
    "WhiteList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00"
    ]
}
```

## UN-BlackList a number

Desciption: **UN-BlackList** un numéro pour un utilisateur donné.

HTTP Request pour UN-BlackList un numéro:
```
/user/blacklist
```

Body:
```
Format: JSON
Definition: Information about the user, and number to BlackList
```

Body example:
```JSON
{
    "token": "$Rtoken",
    "number": "$RVnumber"
}
```

Body details:
```
RVuserId:
Definition: token given on connection
Type: string
Required: true

RVnumber:
Definition: number to BlackList
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: Control List
```

[Definition of Control List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

HTTP response example:
```JSON
{
    "BlackList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00"
    ]
}
```