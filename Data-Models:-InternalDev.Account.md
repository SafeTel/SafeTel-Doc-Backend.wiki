# Data Models: Authentification

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Claim API Key Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-InternalDev.Account#claim-api-key-protocol)
- [Register Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-InternalDev.Account#register-protocol)

---
## Claim API Key Protocol

### ClaimAPIKeyProtocol.Request

Format:
```JSON
{
	"magicnumber": 42,
	"name": "$RVname"
}
```

Description des Right Values:
```
RVmagicnumber:
Definition: 42
Type: int

RVname:
Definition: Contributor's name
Type: string
```

Example:
```JSON
{
	"magicnumber": 42,
	"name": "Random Doc Name"
}
```

### ClaimAPIKeyProtocol.Response

Format:
```JSON
{
	"apiKey": "$RVapiKey",
	"message": "$RVmessage"
}
```

Description des Right Values:
```
RVapiKey:
Definition: API Key
Type: boolean

RVmessage:
Definition: Message
Type: string
```

Example:
```JSON
{
	"apiKey": "API Key here",
	"message": "only one apikey is allowed for an contributor or ip"
}
```

---
## Register Protocol

### RegisterProtocol.Request

Format:
```JSON
{
	"magicnumber": $RVmagicnumber,
	"apiKey": "$RVapiKey",
	"role": "$RVrole",
	"Registration": {
		"username": "$RVusername",
		"email": "$RVemail",
		"password": "$RVpassword",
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
}
```

Description des Right Values:
```
RVmagicnumber:
Definition: 42
Type: int

RVapiKey:
Definition: API Key
Type: string

RVrole:
Definition: User's role
Values: Admin OR Developer
Type: string

RVusername:
Definition: User's username
Type: string

RVemail:
Definition: User's email
Type: string

RVpassword:
Definition: User's password
Type: string
```

Example:
```JSON
{
	"magicnumber": 42,
	"apiKey": "Place API Key here",
	"role": "Developer",
	"Registration": {
		"username": "DevDoc",
		"email": "dev@doc.safetel",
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
}
```

### RegisterProtocol.Response

Format:
```JSON
{
	"created": $RVcreated,
	"username": "$RVusername",
	"token": "$RVtoken"
}
```

Description des Right Values:
```
RVcreated:
Definition: Status of creation
Type: boolean

RVusername:
Definition: Username
Type: string

RVtoken:
Definition: JWT
Type: string
```

Example:
```JSON
{
	"created": true,
	"username": "Putain j'en ai marre de cette doc",
	"token": ""
}
```
