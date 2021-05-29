# Resume of DELETE User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Delete an history call](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#delete-an-history-call)
- [UN-WhiteList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#un-whitelist-a-number)
- [UN-BlackList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Lists#un-blacklist-a-number)

## Delete an history call

Desciption: Retire un appel entrant ou sortant de l'hsitorique.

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
    "userId": "$RVuserId",
    "number": "$RVnumber"
}
```

Body details:
```
RVuserId:
Definition: userId
Type: string

RVnumber:
Definition: number to WhiteList
Type: string
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: TBD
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
    "userId": "$RVuserId",
    "number": "$RVnumber"
}
```

Body details:
```
RVuserId:
Definition: userId
Type: string

RVnumber:
Definition: number to WhiteList
Type: string
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: TBD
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
    "userId": "$RVuserId",
    "number": "$RVnumber"
}
```

Body details:
```
RVuserId:
Definition: userId
Type: string

RVnumber:
Definition: number to BlackList
Type: string
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: TBD
```
