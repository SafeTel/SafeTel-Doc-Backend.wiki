
# Endpoints: Engine

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Verify Number](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Engine#verify-number)
- [Evaluate Call](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Engine#evaluate-call)
- [Reported Count](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints:-Engine#reported-count)

---

## Verify Number

> Requirement(s):
- Avoir un compte
- Avoir une Box liée au compte
- Avoir le token JWT du login de la Box

> Description:

Cette route ne peut être appellée qu'une unique fois au début d'un appel

Verifie un numéro et donne le status du blocage une box authtifiée

En fonction des paramètres:
- severity
- acitivy
De la box requêtant le résulat diffère

> HTTP Endpoint:
```
POST: /engine/verify-number
```

> Body:
```
Format: JSON
Data Model: VerifyNumberProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: VerifyNumberProtocol.Response
```

> Reference:
- [Verify Number Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#verify-number-protocol)

---

## Evaluate Call

> Requirement(s):
- Avoir un compte
- Avoir une Box liée au compte
- Avoir le token JWT du login de la Box

> Description:

Cette route ne peut être appellée qu'une unique fois à la fin d'un appel

Evalue le résultat d'un appel, et enregistre l'appel dans l'historique utilisateur

En prenant acte des choix de signalement de l'utilisateur

> HTTP Endpoint:
```
POST: /engine/evaluate-call
```

> Body:
```
Format: JSON
Data Model: EvaluateCallProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: EvaluateCallProtocol.Response
```

> Reference:
- [Evaluate Call Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#evaluate-call-protocol)

---

## Reported Count

> Requirement(s):
- Avoir un compte
- Avoir le token JWT du login Frontend

> Description:

Donne le nombre de numéros reportés dans la DB

> HTTP Endpoint:
```
GET: /engine/reported-count
```

> Query:
```
Token:
Name: token
Example: /engine/reported-count?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: ReportedCountProtocol.Response
```

> Reference:
- [Reported Count Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models:-Engine#reported-count-protocol)
