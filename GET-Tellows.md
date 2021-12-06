# Resume of GET Tellows

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Verify Number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-Tellows#verify-number)

## Verify Number

Description: Renvoie si un numéro est valide ou doit être bloqué par le boîtier Safetel

HTTP Request pour obtenir la validité d'un numéro de téléphone
```
/service/tellows?phoneNumber="$RVphoneNumber"&magicNumber="RVmagicNumber"
```

Query Strings:
```
RVphoneNumber:
Definition: the phone number we want to check the validity
Type: int & telephonic index and specificities:
- parenthesis '(' & ')'
- dot '.'
- addition operator in Hexadecimal format '+' -> %2B
Required: true
```
```
RVmagicNumber:
Definition: magicNumber
Type: int
Required: true
Value: 42
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Verify Number Response
```

Reference(s):
- [Definition of Verify number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Tellows#verify-number-response)