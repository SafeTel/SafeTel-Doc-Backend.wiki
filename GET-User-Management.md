# Resume of GET User Management

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Management#get-infos)
- [Check Token](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Management#check-token)
- [Reset Token](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Management#reset-token)

## Get Infos

Description: Renvoie les informations d'un utilisateur

HTTP Request pour avoir les informations:
```
/user/getInfos?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Type: List Object of HistoryCall
```

HTTP response example:
```JSON
{
    "email": "waifu@for.win",
    "userName": "Megumin",
    "customerInfos": {
        "firstName": "Megumin",
        "lastName": "Explosion",
        "phoneNumber": "0123456789"
    },
    "localization": {
        "country": "Ko",
        "region": "No",
        "adress": "SuBA"
    }
}
```

## Check Token

Description: Informe sur la validité d'un JWT.

HTTP Request pour vérifier la validité d'un JWT:
```
/user/checkToken?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Type: Single Value, bool
```

HTTP response example:
```JSON
{
    "validity": true,
}
```

## Reset Token

Description: Permets d'obbtenir un nouveau JWT sans passer par la route de login.

HTTP Request pour reccuperer un nouveau JWT:
```
/user/resetToken?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: token given on connection
Type: string
Required: true
```

HTTP response if successful:
```
Code: 200
Format: JSON
Type: Single Value, String
```

HTTP response example:
```JSON
{
    "token": "explosionOfMegumin",
}
```
