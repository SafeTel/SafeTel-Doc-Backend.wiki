# Endpoints: Account.Lists.History

Sur cette page vous trouverez la documentation pour les requêtes suivantes:
- [Get History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-History#get-history)
- [Add to History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-History#add-to-history)
- [Delete from History](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Endpoints%3A-History#delete-from-history)

---

## Get History

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Réccupère l'Historique des appeles entrant et sortant, de l'utilisateur authentifié

> HTTP Endpoint:
```
GET: /account/lists/history
```

> Query:
```
Token:
Name: token
Example: /account/lists/History?token=
```

> HTTP response if successful:
```
Format: JSON
Data Model: HistoryGetProtocol.Response
```

> Reference:
- [Data Model: HistoryGetProtocol.Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-get-protocol)

---

## Add to History

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Rajoute un numéro à l'Historique des appels entrant et sortants, de l'utilisateur authentifié

> HTTP Endpoint:
```
POST: /account/lists/history
```

> Body:
```
Format: JSON
Data Model: HistoryAdditionProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: HistoryGetProtocol.Response
```

> Reference:
- [Data Model: History Addition](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-addition-protocol)
- [Data Model: HistoryGetProtocol.Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-get-protocol)

---

## Delete from History

> Requirement(s):
- Avoir un compte
- Avoir le token JWT

> Description:

Enlève un numéro à l'Historique des appels sortant et entrant, de l'utilisateur authentifié

> HTTP Endpoint:
```
DELETE: /account/lists/history
```

> Body:
```
Format: JSON
Data Model: HistoryDeletionProtocol.Request
```

> HTTP response if successful:
```
Format: JSON
Data Model: HistoryGetProtocol.Response
```

> Reference:
- [Data Model: History Deletion Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-deletion-protocol)
- [Data Model: HistoryGetProtocol.Response](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#history-get-protocol)
