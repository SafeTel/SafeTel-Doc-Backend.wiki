# Data Models User List

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#historycall)
- [Control List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

## HistoryCall

Definition: Informations relatives à un appel entrant ou rentrant.

Format:
```JSON
{
    "HistoryCall": {
        "number": "$RVnumber",
        "origin": "$RVorigin",
        "time": "$RVtime"
    }
}
```

Description of Right Values:
```
RVnumber:
Definition: Number registered by the call
Type: string 

RVorigin:
Definition: Input or Output call
Type: string
Default values: "IN" OR "OUT"

RVtime:
Definition: Time of the call
Type: Unix Timestamp
```

Example:
```JSON
{
    "HistoryCall": {
        "number": "01 00 00 00 00",
        "origin": "IN",
        "time": 1622319355
    }
}
```

## Control List

Definition: Informations relatives à une liste controlée par l'utilisateur.

Format:
```JSON
{
    "ControlList": [
        "$ControlListData"
    ]
}
```

Description of values:
```
ControlListData:
Definition: Number registered by the user
Type: string 
```

Example:
```JSON
{
    "ControlList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00",
        "04 00 00 00 00"
    ]
}
```