# Resume of GET User Lists

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-history)
- [Get WhiteList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-whitelist)
- [Get BlackList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-blacklist)
- [Get GreyList](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/GET-User-Lists#get-greylist)

## Get History

Description: Renvoie la liste des numéros rentrant et sortant d'un utilisateur donné.

HTTP Request pour récuppérer l'historique:
```
/user/history?userId="$RVuserId"
```

Query String:
```
RVuserId:
Definition: Id of the user
Type: string
```

Détails du body de la réponse:
```
TBD
```

## Get WhiteList

Description: Renvoie la liste des numéros dans la **WhiteList** d'un utilisateur donné.

HTTP Request pour récuppérer la WhiteList:
```
/user/whitelist?userId="$RVuserId"
```

Query String:
```
RVuserId:
Definition: Id of the user
Type: string
```

Détails du body de la réponse:
```
TBD
```

## Get BlackList

Description: Renvoie la liste des numéros dans la **Blacklist** d'un utilisateur donné.

HTTP Request pour récuppérer la Blacklist:
```
/user/blacklist?userId="$RVuserId"
```

Query String:
```
RVuserId:
Definition: Id of the user
Type: string
```

Détails du body de la réponse:
```
TBD
```
## Get GreyList

Description: Renvoie la liste des numéros dans la **WhiteList** et **Blacklist** d'un utilisateur donné.

HTTP Request pour récuppérer la Greylist:
```
/user/greylist?userId="$RVuserId"
```

Query String:
```
RVuserId:
Definition: Id of the user
Type: string
```

Détails du body de la réponse:
```
TBD
```