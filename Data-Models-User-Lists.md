# Data Models User List

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [Control List]()

## Control List

Definition: Informations relatives à une liste controlée par l'utilisateur.

Format:
```JSON
{
    "ControlList": [
        "$ControlListData"
    ]
}
```

Description of values:
```
ControlListData:
Definition: Number registered by the user
Type: string 
```

Example:
```JSON
{
    "ControlList": [
        "01 00 00 00 00",
        "02 00 00 00 00",
        "03 00 00 00 00",
        "04 00 00 00 00"
    ]
}
```


