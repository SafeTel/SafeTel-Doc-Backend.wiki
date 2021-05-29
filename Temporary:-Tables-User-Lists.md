# Resume Tables User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [User](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Temporary%3A-Tables-User-Lists#user)
- [WhiteList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Temporary%3A-Tables-User-Lists#whitelist)
- [BlackList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Temporary%3A-Tables-User-Lists#blacklist)
- [History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Temporary%3A-Tables-User-Lists#history)

## User

Definition: This table is only here to holds the userId and name of the user.

Format:
```JSON
{
    "userId": "$RVuserId",
    "name": "$RVname"
}
```

Description of Right Values:
```JSON
RVuserId:
Definition: id of the user
Type: string
Required: true

RVname:
Definition: name of the user (alpha-numerical)
Type: string
Required: true
```

Example:
```JSON
{
    "userId": "1",
    "name": "Megumin"
}
```

## WhiteList

Definition: This table is only here to holds WhiteListed number(s) of the user.

Format: ControlList

[Definition of ControlList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

Example:
```JSON
{
    "WhiteList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00",
        "04 00 00 00 00"
    ]
}
```

## BlackList

Definition: This table is only here to holds BlackListed number(s) of the user.

Format: ControlList

[Definition of ControlList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#control-list)

Example:
```JSON
{
    "BlackList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00",
        "04 00 00 00 00"
    ]
}
```

## History

Definition: This table is here to holds History of the user.

Format: List Object of HistoryCall

[Definition of HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#historycall)

Example:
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