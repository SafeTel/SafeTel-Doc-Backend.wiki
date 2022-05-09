# Endpoints: Account.Info

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#get-infos)
- [Update Password](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-password)
- [Update Email](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-email)
- [Update Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-infos)

---

## Get Infos

> Description:

Permets d'obtenir des informations de l'utilisateur authentifié

Vous pouvez retrouver les informations de l'utilisateur: [GetInfosProtocol.Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#getinfosprotocolresponse)

> HTTP Endpoint:
```
GET: /account/infos/get-infos
```

> Query:# Endpoints: Account.Info

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#get-infos)
- [Update Password](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-password)
- [Update Email](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-email)
- [Update Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Account.Infos#update-infos)

---

## Get Infos

> Description:

Permets d'obtenir des informations de l'utilisateur authentifié

Vous pouvez retrouver les informations de l'utilisateur: [GetInfosProtocol.Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#getinfosprotocolresponse)

> HTTP Endpoint:
```
GET: /account/infos/get-infos
```

> Query:
```
Token:
Name: token
Example: /account/infos/getInfos?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: GetInfosProtocol.Response
```

> Reference:
- [Data Models: Get Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#get-infos-protocol)

---

## Update Password

> Description:

Modifie le mot de passe de l'utilisateur authentifié à partir de l'ancien mot de passe

> HTTP Endpoint:
```
PATCH: /account/infos/update-password
```

> Body:
```
Format: JSON
Data Model: UpdatePasswordProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdatePasswordProtocol.Response
```

> Reference:
- [Data Models: Update Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#update-password-protocol)

---
## Update Email

> Description:

Modifier l'email de l'utilisateur authentifié

> HTTP Endpoint:
```
PATCH: /account/infos/update-email
```

> Body:
```
Format: JSON
Data Model: UpdateEmailProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateEmailProtocol.Response
```

> Reference:
- [Data Models: Update Email Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#update-password-protocol)

---

## Update Infos

> Description:

Modifier les informations de l'utilisateur authentifié

> HTTP Endpoint:
```
PATCH: /account/infos/update-infos
```

> Body:
```
Format: JSON
Data Model: UpdateInfosProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateInfosProtocol.Response
```

> Reference:
- [Data Models: Update Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#update-infos-protocol)

```
Token:
Name: token
Example: /account/infos/getInfos?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: GetInfosProtocol.Response
```

> Reference:
- [Data Models: Get Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#get-infos-protocol)

---

## Update Password

> Description:

Modifie le mot de passe de l'utilisateur authentifié à partir de l'ancien mot de passe

> HTTP Endpoint:
```
PATCH: /account/infos/update-password
```

> Body:
```
Format: JSON
Data Model: UpdatePasswordProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdatePasswordProtocol.Response
```

> Reference:
- [Data Models: Update Password Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#update-password-protocol)

---
## Update Email

> Description:

Modifier l'email de l'utilisateur authentifié

> HTTP Endpoint:
```
PATCH: /account/infos/update-email
```

> Body:
```
Format: JSON
Data Model: UpdateEmailProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateEmailProtocol.Response
```

> Reference:
- [Data Models: Update Email Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Account.Infos#update-password-protocol)

---

## Update Infos

> Description:

Modifier les informations de l'utilisateur authentifié

> HTTP Endpoint:
```
PATCH: /account/infos/update-infos
```

> Body:
```
Format: JSON
Data Model: UpdateInfosProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateInfosProtocol.Response
```

> Reference:
- [Data Models: Update Infos Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Infos#update-infos-protocol)
