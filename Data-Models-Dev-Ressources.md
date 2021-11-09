# Data Models Dev Ressources

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [Health Check Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#health-check-response)
- [Claim API Key Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#claim-api-key-request)
- [Claim API Key Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#claim-api-key-response)
- [Register AdminDev Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#register-admindev-request)
- [Register AdminDev Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#register-admindev-response)

## Health Check Response

Definition: Informations relatives à la condition de stabilitée du serveur.

Format:
```JSON
{
    "dbConnection": $RVdbConncetion,
    "stability": "$RVstability"
}
```

Description des Right Values:
```
RVdbConncetion:
Definition: Connection to the DB
Type: bool

RVstability:
Definition: Stability of the server.
Type: bool
```

## Claim API Key Request

Definition: Nom du contributeur pour accèder à une clé API.

Format:
```JSON
{
	"name": $RVname,
	"magicNumber": 84
}
```

Description des Right Values:
```
RVname:
Definition: Contributor's name
Type: string
```

Example:
```JSON
{
	"name": "Miku Nakano",
	"magicNumber": 84
}
```

## Claim API Key Response

Definition: Résultat d'une demande de clé API.

Format:
```JSON
{
    "apiKey": $RVapiKey,
    "message": "only one apikey is allowed for an contributor or ip"
}
```

Description des Right Values:
```
RVapiKey:
Definition: API Key
Type: string
```

## Register AdminDev Request

Definition: Demande de création de compte d'un compte Admin ou Dev.

Format:
```JSON
{
	"magicNumber": 84,
	"apiKey": $RVapiKey,
	"role": $RVrole,
	"registration": {
		"userName": $RVuserName,
		"email": $RVemail,
		"password": $RVpassword
	}
}
```

Description des Right Values:
```
RVapiKey:
Definition: API Key
Type: string

RVrole:
Definition: "admin" OR "dev"
Type: string

RVuserName:
Definition: user name
Type: string

RVemail:
Definition: email
Type: string

RVpassword:
Definition: password
Type: string
```

Example:
```JSON
{
	"magicNumber": 84,
	"apiKey": "false api key",
	"role": "dev",
	"registration": {
		"userName": "Miku Nakano",
		"email": "miku.nakano@waifu.moe",
		"password": "Nakano's Penthouse"
	}
}
```

## Register AdminDev Response

Definition: Résultat d'une demande de clé API.

Format:
```JSON
{
    "created": $RVcreated,
    "userName": $RVuserName,
    "token": $RVtoken
}
```

Description des Right Values:
```
RVcreated:
Definition: creation status
Type: bool

RVuserName:
Definition: use name of the account
Type: string

RVtoken:
Definition: JWT
Type: string
```