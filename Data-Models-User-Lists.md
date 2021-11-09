# Data Models User List

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#historycall)
- [Number List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-list)
- [Number Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-request)
- [Add History Call Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#add-history-call-request)
- [Add History Call Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#add-history-call-response)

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

## Number List

Definition: Informations relatives à une liste de numéros controlée par l'utilisateur.

Format:
```JSON
{
    "NumberList": [
        "$NumberListData"
    ]
}
```

Description of values:
```
NumberListData:
Definition: Number given by the user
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

## Number Request

Definition: Relative information à la demande de rajout d'un numéro à l'une de ses listes.

Format:
```JSON
{
    "token": "$RVtoken",
    "number": "$RVnumber"
}
```

Description des Right Values:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true

RVnumber:
Definition: number to perform the action
Type: string
Required: true
```

Example:
```JSON
{
    "token": "ygeklazeLZETE6T17TdgD271GE&èéç9GE",
    "number": "01 00 00 00 00"
}
```


## Add History Call Request

Definition: Ajout d'un appel à l'historique d'un utlisateur.

Format:
```JSON
{
	"token": $RVtoken,
    "HistoryCall": {
        $RVHistoryCall
    }
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT
Type: string

RVHistoryCall:
DataModel: HistoryCall
```

Example:
```JSON
{
	"token": "MikuNakanoIsMyWaifu",
    "HistoryCall": {
        "number": "456789",
        "origin": "IN",
        "time": 1245678904567
    }
}
```

References:
- [HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#historycall)

## Add History Call Response

Definition: Résultat d'une tentative d'ajout d'un appel à l'historique d'un utilisateur donné.

Format:
```JSON
{
    "success": $RVsuccess,
}
```

Description des Right Values:
```
RVsuccess:
Definition: adding history call status
Type: bool
```