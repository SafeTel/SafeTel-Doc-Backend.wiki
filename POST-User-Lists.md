# Resume of POST User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [WhiteList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Lists#whitelist-a-number)
- [BlackList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Lists#blacklist-a-number)

## WhiteList a number

Desciption: **Whitelist** un numéro pour un utilisateur donné et retourne la **WhiteList** de l'utilisateur donné.

HTTP Request pour WhiteList un numéro:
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
RVtoken:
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

## BlackList a number

Desciption: **BlackList** un numéro pour un utilisateur donné, et retourne la **BlackList** d'un utilisateur donné.

HTTP Request pour BlackList un numéro:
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
    "token": "$RVtoken",
    "number": "$RVnumber"
}
```

Body details:
```
RVtoken:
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
