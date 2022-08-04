# Endpoints: Embedded

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Login Box](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#login-box)
- [Reverse Evaluation](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#reverse-evluation)
- [Report Error](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Embedded#report-error)

---
## Login Box

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir une Box lié à un compte

> Description:

Permets à une Box d'obtenir un token JWT permettant d'accèder aux routes dédiés au boitier

> HTTP Endpoint:
```
POST: /embedded/login-box
```

> Body:
```
Format: JSON
Data Model: LoginBoxProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: LoginBoxProtocol.Response
```

> Reference:
- [Data Models: Login Box Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Embedded#login-box-protocol)

---
## Reverse Evaluation

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir une Box lié à un compte

> Description:

Permets d'inverser une évluation faite par [/engine/evaluate-call](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Engine#evaluate-call)

Le numéro sera notamment ajouté ou retirer de la Blacklist de l'utilisateur authentifié en fonction


> HTTP Endpoint:
```
POST: /embedded/reverse-evaluation
```

> Body:
```
Format: JSON
Data Model: ReverseEvaluationProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ReverseEvaluationProtocol.Response
```

> Reference:
- [Data Models: Reverse Evaluation Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Embedded#reverse-evaluation-protocol)

---
## Report Error

> Requirement(s):
- Avoir un compte
- Avoir le token JWT
- Avoir une Box lié à un compte

> Description:

Permets d'envoyer une dans la DB, cette route est uniquement prevue pour le logging d'erreurs


> HTTP Endpoint:
```
POST: /embedded/report-error
```

> Body:
```
Format: JSON
Data Model: ReportErrorProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: ReportErrorProtocol.Response
```

> Reference:
- [Data Models: Report Error Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Embedded#report-error-protocol)
