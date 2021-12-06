# Data Models Tellows

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [Verify Number Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Tellows#verify-number-request)
- [Verify Number Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Tellows#verify-number-response)

## Verify Number Request



## Verify Number Response

Format:
```JSON
{
    "valid": $RVvalid
}
```

Description des Right Values:
```
$RVvalid:
Definition: Define if the phone number is valid and should not be blocked
Type: bool
```