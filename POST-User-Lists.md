# Resume of POST User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [WhiteList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Lists#whitelist-a-number)
- [BlackList a number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Lists#blacklist-a-number)
- [Add History Call](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Lists#add-history-call)

## WhiteList a number

Desciption: **Whitelist** un numéro pour un utilisateur donné et retourne la **WhiteList** de l'utilisateur donné.

HTTP Request pour WhiteList un numéro:
```
/user/whitelist
```

Body:
```
Format: JSON
Data Model: Number Request
Definition: Information about the user, and number to WhileList
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Number List
```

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

References:
- [Number Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-request)
- [Number List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-list)


## BlackList a number

Desciption: **BlackList** un numéro pour un utilisateur donné, et retourne la **BlackList** d'un utilisateur donné.

HTTP Request pour BlackList un numéro:
```
/user/blacklist
```

Body:
```
Format: JSON
Data Model: Number Request
Definition: Information about the user, and number to WhileList
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Number List
```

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

References:
- [Number Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-request)
- [Number List](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#number-list)



## Add History Call

Desciption: Rajouter dans la base de donné un appel à l'historique d'un utilisateur donné

HTTP Request:
```
/user/history
```

Body:
```
Format: JSON
Data Model: Add History Call Request
Definition: An history Call.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Add History Call Response
```

References:
- [Definition of History Call Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#add-history-call-request)
- [Definition of  History Call Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Lists#add-history-call-response)