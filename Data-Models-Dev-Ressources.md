# Data Models Dev Ressources

Data Models est une page pour expliquer le format de donnés reçu sur/par le serveur.

Sur cette page vous trouverez les références pour **Data Models** suivant:
- [Health Check Response]()

## Health Check Response

Definition: Informations relatives à la condition de stabilitée du serveur.

Format:
```JSON
{
    "dbConnection": $RVdbConncetion,
    "stability": "$RVstability"
}
```

Description des Right Values:
```
RVdbConncetion:
Definition: Connection to the DB
Type: bool

RVstability:
Definition: Stability of the server.
Type: bool
```