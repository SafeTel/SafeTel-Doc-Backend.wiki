# Data Models User Management

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- []()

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

