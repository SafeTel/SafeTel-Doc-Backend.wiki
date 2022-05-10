# Data Models: Account

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Delete Account Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account#delete-account-protocol)

---

## Delete Account Protocol

### DeleteAccountProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
    "username": "$RVusername"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVusername:
Definition: Username of the account
Type: string
```

> Example:
```JSON
{
    "token": "place a jwt here",
    "username": "MikuNakano"
}
```

### DeleteAccountProtocol.Response

> Format:
```JSON
{
    "deleted": $RVdeleted
}
```

> Description des Right Values:
```
RVdeleted:
Definition: Status of deletion
Type: boolean
```

> Example:
```JSON
{
     "deleted": true
}
```
