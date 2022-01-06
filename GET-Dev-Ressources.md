# Resume of GET Dev Ressources

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Health Check](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-Dev-Ressources#health-check)

## Health Check

**WARNING**: Cette route requiert un token dev ou admin pour recevoir une réponse.

Description: Renvoie la condition actuelle du serveur.

HTTP Request pour réccuppérer la condition de stabilitée du serveur:
```
/server/healthCheck?token="$RVtoken"
```

Query String:
```
RVtoken:
Definition: JWT
Type: string
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Health Check Response
```

Reference(s):
- [Definition of Health Check ](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#health-check-response)
