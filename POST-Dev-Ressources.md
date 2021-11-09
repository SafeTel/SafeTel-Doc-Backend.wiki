# Resume of POST Dev Ressources

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Claim API Key](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-Dev-Ressources#claim-api-key)
- [Register AdminDev](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-Dev-Ressources#register-admindev)

## Claim API Key

Description: Crée une clé API en fonction du nom fourni, à partir d'un liste de Contributeur

**WARNING:** Une seule et unique clé API est fourni par contributeur et par IP, demandez à une personne en charge du Backend de vous la redonner en cas de perte

HTTP Request route:
```
/devRessources/claimApiKey
```

Body:
```
Format: JSON
Data Model: Claim API Key Request
Definition: Name of the contributor asking for an api key
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Claim API Key Response
```

References:
- [Definition of Claim API Key Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#claim-api-key-request)
- [Definition of Claim API Key Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#claim-api-key-response)

## Register AdminDev

Description: Permets de créer un compte Admin ou Dev à partir d'une API Key

**WARNING:** Les comptes Admin et Dev ont un haut niveau de permission lors des interractions du serveur, il faut donc limiter la création de compte

HTTP Request route:
```
/devRessources/register
```

Body:
```
Format: JSON
Data Model: Register AdminDev Request
Definition: Minimal information for register as Admin or Dev
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Register AdminDev Response
```

References:
- [Definition of Register AdminDev Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#register-admindev-request)
- [Definition of Register AdminDev Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-Dev-Ressources#register-admindev-response)
