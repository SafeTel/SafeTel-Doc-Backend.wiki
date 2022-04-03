# Magi Architecture

Cette page décrit le fonctionement global de Magi par son architecture.

Vous trouverez les références suivantes sur cette page:
- [Architecture](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#architecture)
- [Models](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#models)
- [Engine](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#engine)
- [Logic](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#logic)
- [Infrastructure](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#infrastructure)
- [Endpoints](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi#endpoints)

---
## Architecture

Magi a été designée à partir de la [Beta 1.0](https://github.com/SafeTel/SafeTel-Back/releases/tag/Beta-1.0) pour être un serveur suivant l'architectural design dit ``Onion Architecture`` également des fois nommé ``Clean Architecture``.

Le serveur se base sur une architecture de ``Service`` et ``Micro-Service``.

Ce choix a été fait afin de préserver la confidentialitée des informations traitées par le serveur.

Les valeurs architecturales du serveur sont:
- **Least Privileges**
- **Deny By Default**
- **Clean Code**
- **Less Is More**
- **KISS**

Voici un léger schéma de **Magi**:
![Page 1](https://user-images.githubusercontent.com/47443552/161411688-d164a168-0223-4a08-a57d-69f7099b1345.png)

**Models** jouent un rôle clé dans le serveur étant donné la volontée de controler les informations y étant traitées.

**Engine** est le moteur permettant de gérer toutes les évaluations de numéro dépendant du niveau de sévéritée choisie par l'utilisateur.

**Logic** représente la logique pur du serveur servant à triter des informations sans aucune forme d'infrastructure.

**Infrastructure** cette partie du serveur sert l'infrastructure mais ne représente pas les endpoints.

**Endpoints** cette partie sert les points de terminaisons du serveur, et en est son unique rôle.

> Précision Technique:

Le ``Python3`` présente des limitation technique quand à la ``Dependancy Injection``.

La D.I. présente en ``Python3`` ne représente le design pattern du même nom.

Il a donc été décide de développer **Magi** sans ce design Pattern.

---
## Models

Un modèle est une un classe qui permerts d'y charger et décharger de la donnée sous forme de ``JSON`` et également de vérifier la donnée contenue.

Tout le serveur repose sur ce principe d'automatisation du chargement et de vérification des données.

Ce choix a été fait pour assurer de **traiter des données fiable** et sur le principe de **Least Privileges**.

Tous les modèles partent des abstractions disponibles dans ``src/Models/ModelAbstractions/``.

Chaque modèle doit être capable de / se doit de:
- Hériter d'une abstraction de modèle (JObject / JParent)
- Recevoir de la donnée
- Vérfier chaque élément charger, son type et son null statement
- Avoir des Objets si le besoin est

> Précision Technique:

Les modèles tel qu'ils ont été développés (notamment le **modeling**) n'existent pas nativement en **Python3**.

Il a été alors décidé de reprendre le principe d'un librairie ``JSON`` populaire en **.NET**.

[**Newtonsoft.Json**](https://github.com/JamesNK/Newtonsoft.Json) est une librairie ``JSON`` permettant de traier de la donnée via du modeling, se basant sur des abstractions de ``JObject``.


---
## Engine

**Engine** la partie du serveur servant à évaluer des numéros de téléphones.

Cette partie peut-être considérée comme un sous-projet inclus dans le serveur.

Cette décision par de la volontée de détacher le moteur afin de pouvoir être interchangable mais également déportable.

Etant une partie indépendante du projet **Engine** a ses propres sous parties:
- Models
- Infrastructure
- Logic

Ces parties gardent la même architecture que les parties présentent ici, cependant **Engine** obtiendra une documentation dédie lorsque son développement sera suffisement avancé.

---
## Logic

**Logic** sert l'évalutaion purement logique du serveur, cette partie **DOIT RESTER PROTEGER DE TOUTE INFRASTRUCTURE**.

Toutes les données traitées par cette partie doit être vérifiée.

Les informations les plus sensibles qui sont traitées en local doivent être évaluée par cette partie de Magi.

Cette partie peut servir à:
- Services
- Factory
- Bridge

---
## Infrastructure

**Infrastructure** est la partie du serveur servant le réseau et toutes les interractions avec des services extérieurs.

Cette partie du serveur peut recevoir des données érronées ou malicieuses.

Aucune logique n'est acceptée dans cette partie du serveur ou de la logique servant la sécuritée ou ne pouvant être déportée.

Ce choix est motivé par l'architectural design ``Onion Architecture`` afin de retranscrire au mieux les informations servies par le service ou le résultat infrastructurel reçu.

> Précision technique:

Lorsqu'une base de donnée fait effet dans cette partie la DB se doit d'être représentée de 2 manières:
- Low-Level DB
- High-Level DB

``Low-Level DB``:
- est une classe flexible permettant d'opérer de nombreuses opérations
- a un lien direct avec la DB au niveau infrastructurel
- peut être **UNIQUEMENT UTILISE PAR LA DB High-Level**

``High-Level DB``:
- a des méthodes strictes et éxigeantes afin de s'éxécuter
- est une classe n'étant **pas** directement connectée à DB au niveau infrastructurel
- **toutes les interractions infrastructurelles doivent passer par la DB Low-Level**

Ce choix est dicté par l'``Onion Architecture`` notamment est sert la sécuritée des DB et l'intégritée des données de la DB.

---
## Endpoints

**Endpoints** est la partie servant à dployer les points de terminaisons de **Magi**.

Cette partie doit suivre de manière stricte le même format en recevant une requête toutes les données doient être directement redirigées vers le modèle de requête de l'endpoint et évaluer les modèle.

De la même manière toutes les réponses d'endpoints doivent être également chargés dans des modèles et évaluer les données.

Ce choix strict est motivé par la volontée de ne pas renvoyer de la donnée fausse ou éronnée au requêteur.

Chaque endpoint se doit d'impéritavement de suivre les valeurs du serveur de la mnière la plus strict possible, notamment:
- **Least Privileges**
- **Less Is More**
- **KISS**

Du fait de la valeur ``KISS`` un endpoint se doit d'appeller toute sa logique via un seul et unique appel.
