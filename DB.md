# Database Details

Cette page détaille les format de donnees de la DB de Magi.

Vous trouverez les références suivantes sur cette page:
- [Melchior]()
- [Balthasar]()
- [Balthasar02]()

---
> ## **Melchior**

**Melchior** est la collection de DB servant aux donnees relative aux users.
Dans cette collection de DB nous retrouvons les DB suivantes:
- User
- Blacklist
- Whitelist
- History

> User

Cette DB sert a stocker les informations basiques d'un account.

Format:
```json
{
  "email": "asuka@the.best",
  "username": "Louis",
  "password": "9f88a8340b930f7e5bf756907a4",
  "guid": "bd855fd5-d169-421a-8c93-12a0e8773c1e",
  "role": "user",
  "CustomerInfos": {
    "firstName": "Asuka",
    "lastName": "Langley",
    "phoneNumber": "0100000000"
  },
  "Localization": {
    "country": "Terra",
    "region": "4568",
    "address": "2 view Useless Aqua"
  },
  "Administrative": {
    "passwordlost": false
  }
}
```

Particular explanations:
```sh
$password: hashed password

$role: role of the account

$Administrative.$passwordlost: unlock password reset
```

> Whitelist & Blacklist

Cette DB sert a stocker les numeros bloques et approuves par l'utilisateur.

```json
{
  "guid": "bd855fd5-d169-421a-8c93-12a0e8773c1e",
  "PhoneNumbers": [
    "061123445999"
  ]
}
```

> History

Cette DB sert a stocker les numeros bloques et approuves par l'utilisateur.

```json
{
  "guid": "bd855fd5-d169-421a-8c93-12a0e8773c1e",
  "History": [
    {
      "number": "string",
      "status": "Blocked",
      "time": "321"
    }
  ]
}
```

---
> ## **Balthasar**

**Balthasar** est la collection de DB servant aux donnees relative aux boitiers des users.
Dans cette collection de DB nous retrouvons les DB suivantes:
- UnclaimedBoxes
- Boxes

> UnclaimedBoxes

Cette DB sert a stocker les boitiers encore non initialise par le user de ce boitier.

```json
{
  "boxid": "bdasdsa5fd5-d169-dadsad-8c93-dsadsad7d6as786dsa"
}
```

> Boxes

Cette DB sert a stocker les boitiers initialise par le user.

```json
{
  "guid": "bd855fd5-d169-421a-8c93-12a0e8773c1e",
  "Boxes": [
    {
      "boxid": "bdasdsa5fd5-d169-dadsad-8c93-dsadsad7d6as786dsa",
      "call": false,
      "ip": "",
      "activity": true,
      "severity": "Normal",
      "Reports": []
    }
  ]
}
```

---
> ## **Balthasar02**

**/!\ WARNING /!\:** This data is extremely precious.

**Balthasar02** est la collection de DB servant aux donnees relative aux numeros de telephone.
Dans cette collection de DB nous retrouvons les DB suivantes:
- FR-0033

> FR-0033

Cette DB sert a stocker les numeros francais repertories et leur donnees.

```json
{
  "number": "0623445678",
  "identifier": "0033",
  "score": "4",
  "calls": "18",
  "reportedcalls": "11",
  "blockedcalls": "0",
  "Reports": [
    {
      "guid": "940030a5-07eb-4548-b977-fa10a7362c39",
      "boxid": "13467890",
      "timestamp": "1664059424.2478478"
    }
  ]
}
```

Particular explanations:
```sh
$score: higher is better
```