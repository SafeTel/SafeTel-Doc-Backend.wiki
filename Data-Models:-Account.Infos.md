# Data Models: Account.Infos

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Get Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#get-infos-protocol)
- [Update Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#update-password-protocol)
- [Update Email Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#update-email-protocol)
- [Update Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#update-infos-protocol)

---

## Get Infos Protocol

### GetInfosProtocol.Response

> Format:
```JSON
{
	"email": "$RVemail",
	"username": "$RVusername",
	"CustomerInfos": {
		"firstName": "$RVfirstName",
		"lastName": "$RVlastName",
		"phoneNumber": "$RVphoneNumber"
	},
	"Localization": {
		"country": "$RVcountry",
		"region": "$RVregion",
		"address": "$RVaddress"
	}
}
```

> Description des Right Values:
```
RVemail:
Definition: Email linked to the account.
Type: string

RVusername:
Definition: User name on the account.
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
	"email": "asukathebest@bbbb.cccc",
	"username": "Megumin",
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

---
## Update Password Protocol

### UpdateEPasswordProtocol.Request

> Format:
```JSON
{
	"token": "$RVtoken",
    "oldpassword": "$RVoldpassword",
    "newpassword": "$RVnewpassword"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVoldpassword:
Definition: Old password
Type: string

RVnewpassword:
Definition: New password
Type: string
```

> Example:
```JSON
{
	"token": "place jwt here",
	"oldpassword": "pwddoc",
	"newpassword": "newdocpwd"
}
```

### UpdateEmailProtocol.Response

> Format:
```JSON
{
	"updated": $RVupdated
}
```

> Description des Right Values:
```
RVupdated:
Definition: Status of updation
Type: boolean
```

> Example:
```JSON
{
	"updated": false
}
```

---

## Update Email Protocol

### UpdateEmailProtocol.Request

> Format:
```JSON
{
	"token": "$RVtoken",
    "email": "$RVemail"
}
```

> Description des Right Values:
```
RVtoken:
Definition: token JWT
Type: string

RVemail:
Definition: New email
Type: string
```

> Example:
```JSON
{
    "token": "place a jwt here",
	"email": "asuka@the.best",
}
```

### UpdateEmailProtocol.Response

> Format:
```JSON
{
	"updated": $RVupdated
}
```

> Description des Right Values:
```
RVupdated:
Definition: Status of updation
Type: boolean
```

> Example:
```JSON
{
	"updated": false
}
```

---

## Update Infos Protocol

### UpdateInfosProtocol.Request

> Format:
```JSON
{
    "token": "$RVtoken",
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
RVtoken:
Definition: token JWT
Type: string

RVusername:
Definition: User name on the account.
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
    "token": "place a JWT here",
    "CustomerInfos": {
        "firstName": "Asuka",
        "lastName": "Langley",
        "phoneNumber": "00 00 00 00 00"
    },
    "Localization": {
        "country": "USA",
        "region": "California",
        "address": "39"
    }
}
```

### UpdateInfosProtocol.Response

> Format:
```JSON
{
	"updated": $RVupdated
}
```

> Description des Right Values:
```
RVupdated:
Definition: Status of updation
Type: boolean
```

> Example:
```JSON
{
	"updated": false
}
```