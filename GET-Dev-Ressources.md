# Resume of GET Dev Ressources

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Health Check](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-Dev-Ressources#health-check)

## Health Check

Description: Renvoie la condition actuelle du serveur.

HTTP Request pour réccuppérer la condition de stabilitée du serveur:
```
/server/healthCheck?magicNumber="$RVmagicNumber"
```

Query String:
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
Data Model: Health Check Response
```

Reference(s):
- [Definition of Health Check ](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#health-check-response)
