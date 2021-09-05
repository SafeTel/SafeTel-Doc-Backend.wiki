# Resume of DELETE User Management

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Delete Account](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/DELETE-User-Management#delete-account)

## Delete Account

Description: Supprime toutes les informations relatives à un compte sur la DB.

HTTP Request route pour Register:
```
/user/deleteAccount
```

Body:
```
Format: JSON
Data Model: Delete Account Request
Definition: Relative information to authenticate the user.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Delete Account Response
```

References:
- [Delete Account Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#delete-account-request)
- [Delete Account Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#delete-account-response)