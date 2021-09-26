# Resume of GET User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-history)
- [Get WhiteList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-whitelist)
- [Get BlackList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-blacklist)
- [Get GreyList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-greylist)

## Get History

Description: Renvoie la liste des numéros rentrant et sortant d'un utilisateur donné.

HTTP Request pour récuppérer l'historique:
```
/user/history?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Type: List Object of HistoryCall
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

## Get WhiteList

Description: Renvoie la liste des numéros dans la **WhiteList** d'un utilisateur donné.

HTTP Request pour récuppérer la WhiteList:
```
/user/whitelist?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true
```

Détails du body de la réponse:
```
Code: 200
Format: JSON
Type: Control List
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

## Get BlackList

Description: Renvoie la liste des numéros dans la **Blacklist** d'un utilisateur donné.

HTTP Request pour récuppérer la Blacklist:
```
/user/blacklist?token="$RVtoken"
```

Query String:
```
RVuserId:
Definition: token given on connection
Type: string
Required: true
```

Détails du body de la réponse:
```
Code: 200
Format: JSON
Type: Control List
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

## Get GreyList

Description: Renvoie la liste des numéros dans la **WhiteList** et **Blacklist** d'un utilisateur donné.

HTTP Request pour récuppérer la Greylist:
```
/user/greylist?token="$RVtoken"
```

Query String:
```
RVuserId:
Definition: token given on connection
Type: string
Required: true
```

Détails du body de la réponse:
```
Code: 200
Format: JSON
Type: Double Control List
```

[Definition of Control List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

HTTP response example:
```JSON
{
    "WhiteList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00"
    ],
    "BlackList": [
        "04 00 00 00 00",
        "05 00 00 00 00",
        "06 00 00 00 00"
    ]
}
```
