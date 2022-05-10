# Data Models: Embeded

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Model(s)** suivant:
- [Update Avaibality Protocol](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-InternalDev.Embeded#update-avaibality-protocol)

---
## Update Avaibality Protocol

### UpdateAvaibalityProtocol.Request

> Format:
```JSON
{
	"version": $RVversion
}
```

> Description des Right Values:
```
RVversion:
Definition: Version
Type: float
```

> Example:
```JSON
{
	"version": 1.0
}
```

### UpdateAvaibalityProtocol.Response

> Format:
```JSON
{
	"update": $RVupdate
}
```

> Description des Right Values:
```
RVupdate:
Definition: Define if the embeded needs a update
Type: boolean
```

> Example:
```JSON
{
	"update": true
}
```
