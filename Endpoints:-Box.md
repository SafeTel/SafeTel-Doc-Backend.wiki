# Endpoints: Box

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Box Infos](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#box-infos)
- [Update Activity](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#update-activity)
- [Update Severity](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#update-severity)

---
## Box Infos

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Permets d'obtenir les informations de Box pour un utilisateur authentifié

> HTTP Endpoint:
```
GET: /embedded/box-infos
```

> Query:
```
Token:
Name: token
Example: /embedded/box-infos?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: BoxInfos.Response
```

> Reference:
- [Data Models: Box Infos Protocol]()

---
## Update

> Description:

Permets de savoir si une mise à jour OTA est disponible pour une box

**WARNING:** This endpoint is a placeholder, so there is no Model

> HTTP Endpoint:
```
POST: /embedded/update
```

> Body:
```
Format: JSON
```

> HTTP response if successful:
```
Format: JSON
```

---
## Update Activity

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir une Box lié à un compte

> Description:

Permets de mettre à jour le status d'activité d'une Box de l'utilisateur authentifié

L'activité a une influence sur le blocage des numéros

> HTTP Endpoint:
```
POST: /embedded/update-activity
```

> Body:
```
Format: JSON
Data Model: UpdateActivityProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateActivityProtocol.Response
```

> Reference:
- [Data Models: Update Activity Protocol]()

---
## Update Severity

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir une Box lié à un compte

> Description:

Permets de mettre à jour le status de severitée d'une Box de l'utilisateur authentifié

La sévéritée a une influence sur le blocage des numéros

> HTTP Endpoint:
```
POST: /embedded/update-severity
```

> Body:
```
Format: JSON
Data Model: UpdateSeverityProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: UpdateSeverityProtocol.Response
```

> Reference:
- [Data Models: Update Severity Protocol]()
