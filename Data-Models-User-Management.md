# Data Models User Management

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [Register Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#register-request)
- [Register Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#register-response)
- [Login Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#login-request)
- [Login Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#login-response)
- [Delete Account Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#delete-account-request)
- [Delete Account Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#delete-account-response)
- [Update Email Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-email-request)
- [Update Email Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-email-response)
- [Update Personal Informations Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-personal-informations-request)
- [Update Personal Informations Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-personal-informations-response)

## Register Request

Definition: Relative information de l'utilisateur requisent pour créer un compte.

**WARNING:** Etant donné qu'aucun token ne peut être envoyé un magicNumber est pris qui aura toujours comme valeur (int) 42.

Format:
```JSON
{
    "magicNumber": 42,
    "email": "$RVemail",
    "userName": "$RVuserName",
    "password": "$RVpassword",
    "customerInfos": {
        "firstName": "$RVfirstName",
        "lastName": "$RVlastName",
        "phoneNumber": "$RVphoneNumber"
    },
    "localization": {
        "country": "$RVcountry",
        "region": "$RVregion",
        "adress": "$RVadress"
    }
}
```

Description des Right Values:
```
RVemail:
Definition: Email linked to the account.
Type: string

RVuserName:
Definition: User name on the account.
Type: string

RVpassword:
Definition: Password for this account.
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

Example:
```JSON
{
    "magicNumber": 42,
    "email": "aaaaa@bbbb.cccc",
    "userName": "Megumin",
    "password": "pwd",
    "customerInfos": {
        "firstName": "Megumin",
        "lastName": "Konosuba",
        "phoneNumber": "0100000000"
    },
    "localization": {
        "country": "Terra",
        "region": "4568",
        "adress": "2 view Useless Aqua"
    }
}
```

## Register Response

Definition: Reponse quand à la création du compte sur la base de données.

Format:
```JSON
{
  "created": $RVcreated,
  "userName": "$RVuserName",
  "token": "$RVtoken"
}
```

Description des Right Values:
```
RVcreated:
Definition: Status of creation of the account.
Type: bool

RVuserName:
Definition: Name of the account.
Type: string

RVtoken:
Definition: JWT, this will be used to every route holding informations.
Type: string
```

Example:
```JSON
{
  "created": true,
  "userName": "Megumin",
  "token": "ekzagkzaeBKLUBEZAeukmHAZKUEHAeazheaheKUAHZEKZA828931H3HZEI812"
}
```

## Login Request

Definition: Relative information de l'utilisateur requisent pour créer un compte.

**WARNING:** Etant donné qu'aucun token ne peut être envoyé un magicNumber est pris qui aura toujours comme valeur (int) 42.

Format:
```JSON
{
    "magicNumber": 42,
    "email": "$RVemail",
    "password": "$RVpassword"
}
```

Description des Right Values:
```
RVemail:
Definition: Email linked to the account.
Type: string

RVpassword:
Definition: Password linked to the account.
Type: string
```

Example:
```JSON
{
    "magicNumber": 42,
    "email": "aaaaa@bbbb.cccc",
    "password": "pwd"
}
```

## Login Response

Definition: Information relative à l'état de la tentative de login.

Format:
```JSON
{
  "userName": "$RVuserName",
  "token": "$RVtoken"
}
```

Description des Right Values:
```
RVuserName:
Definition: User name of this account.
Type: string

RVtoken:
Definition: JWT, this will be used to every route holding informations.
Type: string
```

Example:
```JSON
{
  "userName": "Megumin",
  "token": "JKZJHEKJZHEKUHZAdzahukehkuZHKUEhzauheHZUKEAKUEHZA62536163ZJEG7GE12G1U6GE2U6G"
}
```

## Delete Account Request

Definition: Information relative à la suppression d'un compte.

Format:
```JSON
{
	"token": "$RVtoken",
	"userName": "$RVuserName"
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT, token get during register or login.
Type: string

RVuserName:
Definition: User name of this account, this field should be used as a manual verification.
Type: string
```

Example:
```JSON
{
  "token": "JKZJHEKJZHEKUHZAdzahukehkuZHKUEhzauheHZUKEAKUEHZA62536163ZJEG7GE12G1U6GE2U6G",
  "userName": "Megumin"
}
```

## Delete Account Response

Definition: Information relative à l'état de la tentative de suppression du compte.

Format:
```JSON
{
  "deleted": "$RVdeleted"
}
```

Description des Right Values:
```
RVdeleted:
Definition: Status of the deletion of the account
Type: bool
```

Example:
```JSON
{
  "deleted": true
}
```

## Update Email Request

Definition: Information relative à la mise à jour de l'email d'un compte.

Format:
```JSON
{
  "token": "$RVtoken",
  "email": "$RVemail"
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT, token get during register or login.
Type: string

RVemail:
Definition: new email of the account
Type: string
```

Example:
```JSON
{
  "token": "JNEMZKHKAEHUZuhezaiuheip7AEZ872368271KhueuZA4DAJN",
  "email": "email@sample.com"
}
```

## Update Email Response

Definition: Information relative à la tentative de mise à jour de l'email d'un compte.

Format:
```JSON
{
  "updated": "$RVupdated"
}
```

Description des Right Values:
```
RVupdated:
Definition: status of the updated email
Type: string
```

```JSON
{
  "updated": true
}
```

## Update Personal Informations Request

Definition: Information relative à la tentative de mise à jour de l'email d'un compte.

Format:
```JSON
{
    "token": $RVtoken,
    "PersonalInformations": {
        "userName": "$RVuserName",
        "customerInfos": {
            "firstName": "$RVfirstName",
            "lastName": "$RVlastName",
            "phoneNumber": "$RVphoneNumber"
        },
        "localization": {
            "country": "$RVcountry",
            "region": "$RVregion",
            "adress": "$RVadress"
        }
    }
}
```

Description des Right Values:
```
RVtoken:
Definition: JWT.
Type: string

RVuserName:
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

Example:
```JSON
{
    "token": "cuteJWTHere",
    "PersonalInformations": {
        "userName": "Asuka Best Tsundere",
        "customerInfos": {
            "firstName": "Asuka",
            "lastName": "Langley",
            "phoneNumber": "777 999"
        },
        "localization": {
            "country": "Earth",
            "region": "Japan",
            "adress": "Shinji's House"
        }
    }
}
```

## Update Personal Informations Response

Definition: Information relative à la tentative de mise à jour des informations personnelles d'un compte.

Format:
```JSON
{
  "updated": "$RVupdated"
}
```

Description des Right Values:
```
RVupdated:
Definition: status of the updated email
Type: string
```

```JSON
{
  "updated": true
}
```
