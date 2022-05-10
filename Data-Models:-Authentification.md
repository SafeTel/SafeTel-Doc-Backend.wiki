# Data Models: Authentification

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Register Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#register-protocol)
- [Login Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Authentification#login-protocol)

---

## Register Protocol

### RegisterProtocol.Request

> Format:
```JSON
{
    "magicnumber": $RVmagicnumber,
    "email": "$RVemail",
    "username": "$RVusername",
    "password": "$RVpassword",
    "CustomerInfos": {
        "firstName": "$RVfirstName",
        "lastName": "$RVlastName",
        "phoneNumber": "$RVphoneNumber"
    },
    "Localization": {
        "country": "$RVcountry",
        "region": "$RVregion",
        "address": "$RVadress"
    }
}
```

> Description des Right Values:
```
RVmagicnumber:
Definition: 42
Type: int

RVemail:
Definition: Email of the user to register
Type: string

RVusername:
Definition: Username of the user to register
Type: string

RVpassword:
Definition: Password of the user to register
Type: string

RVfirstName:
Definition: First name of the user.
Type: string

RVlastName:
Definition: Last name of the user.
Type: string

RVphoneNumber:
Definition: Phone numebr of the user.
Type: string

RVcountry:
Definition: Country of the user.
Type: string

RVregion:
Definition: Region of the user.
Type: string

RVaddress:
Definition: Adress of the user.
Type: string
```

> Example:
```JSON
{
    "magicnumber": 42,
    "email": "asuka@the.cutest",
    "username": "Megumin",
    "password": "pwd",
    "CustomerInfos": {
        "firstName": "Megumin",
        "lastName": "Konosuba",
        "phoneNumber": "0100000000"
    },
    "Localization": {
        "country": "Terra",
        "region": "4568",
        "address": "2 view Useless Aqua"
    }
}
```

### RegisterProtocol.Response

> Format:
```JSON
{
	"created": $RVcreated,
	"username": "$RVusername",
	"token": "$RVtoken"
}
```

> Description des Right Values:
```
RVcreated:
Definition: Status of creation
Type: boolean

RVusername:
Definition: Username of the account
Type: string

RVtoken:
Definition: token JWT
Type: string
```

> Example:
```JSON
{
	"created": true,
	"username": "Megumin",
	"token": "JWT here"
}
```

---
## Login Protocol

### LoginProtocol.Request

> Format:
```JSON
{
    "magicnumber": $RVmagicnumber,
    "email": "$RVemail",
    "password": "$RVpassword"
}
```

> Description des Right Values:
```
RVmagicnumber:
Definition: 42
Type: int

RVemail:
Definition: Email of the user to register
Type: string

RVpassword:
Definition: Password of the user to register
Type: string
```

> Example:
```JSON
{
    "magicnumber": 42,
    "email": "asuka@the.best",
    "password": "pwd"
}
```

### LoginProtocol.Response

> Format:
```JSON
{
	"username": "$RVusername",
	"token": "$RVtoken"
}
```

> Description des Right Values:
```
RVusername:
Definition: Username of the account
Type: string

RVtoken:
Definition: JWT
Type: string
```

> Example:
```JSON
{
	"username": "Megumin",
	"token": "JWT here"
}
```
