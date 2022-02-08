# Resume of POST User Management

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Register](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Management#register)
- [Login](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Management#login)
- [Update Email](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Management#update-email)
- [Update Personal Informations](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/POST-User-Management#update-personal-informations)

## Register

Description: Crée un compte sur notre base de données par rapport aux informations relatives.

HTTP Request route pour Register:
```
/user/register
```

Body:
```
Format: JSON
Data Model: Register Request
Definition: Relative information of the user.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Register Response
```

References:
- [Definition of Register Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#register-request)
- [Definition of Register Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#register-response)

## Login

Description: Connexion à un compte présent sur notre base de données par rapport aux informations relatives.

HTTP Request route pour Register:
```
/user/login
```

Body:
```
Format: JSON
Data Model: Login Request
Definition: Minimal informations to log in the user.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Login Response
```

References:
- [Definition of Login Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#login-request)
- [Definition of Login Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#login-response)

## Update Email

Description: Mettre à jour l'email d'un compte par rapport aux informations relatives.

HTTP Request route pour Register:
```
/user/updateEmail
```

Body:
```
Format: JSON
Data Model: Update Email Request
Definition: Minimal informations to update the email of the account.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Update Email Response
```

References:
- [Definition of Update Email Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-email-request)
- [Definition of Update Email Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-email-response)

## Update Personal Informations

Description: Change les informations personnelles relatives à un compte.

HTTP Request route pour changer les infos personelles:
```
/user/changePersonalInfos
```

Body:
```
Format: JSON
Data Model: Update Personal Information Request
Definition: Relative information of the user.
```

HTTP response if successful:
```
Code: 200
Format: JSON
Data Model: Update Personal Informations Response
```

References:
- [Definition of Update Personal Informations Request](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-personal-informations-request)
- [Definition of Update Personal Informations Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models-User-Management#update-personal-informations-response)