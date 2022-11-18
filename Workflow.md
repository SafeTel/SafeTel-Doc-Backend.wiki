# Workflow

Cette page décrit le Workflow global du pole Backend.

Vous trouverez les références suivantes sur cette page:
- [Deroule du Sprint]()
- [Backlog]()
- [Pull Requests]()
- [Communication]()

---
## Deroule du Sprint

Nous travaillons en Scrum ce qui implique des sprints en plusieures phases.
Si vous n'etes pas familier avec la methodologie Scrum, vous pouvez vous informer sur le lien suivant:
```
https://en.wikipedia.org/wiki/Scrum_(software_development)
```

Un sprint est constitue de 3 phases distingues:
- **Kick-Off**
- **Follow-Up**
- **Delivery**

Chaque phase de sprint est separe d'un mois.

Le **Kick-Off** est une phase de presentation des taches et doit egalement etre accompagne d'une charge de travail realise.

Le **Follow-Up** est une phase de mi-sprint permettant de presenter son travail realise.

Le **Delivery** est la phase finale du sprint durant laquelle le travail annonce au Kick-Off doit etre entierement realise.

---
## Backlog

Le backend est compose de deux elements:
- Trello
- PLD

> Trello

Ce document Trello est le document de reference et permets d'avoir un suivi precis des taches en cours et a realiser.

Le Trello se decoupe en 3 divisions:
- **TODO Back** - Travail a realiser
- **En cours** - Travail en cours de realisation
- **Sprint X Termine** - Travail du sprint realise

La division **TODO Back** se decoupe en 3 phases represenantant chaqu'une une phase de sprint:
- **Phase 1** - Kick-Off
- **Phase 2** - Follow-Up
- **Phase 3** - Delivery

Il y a egalement un system de tags permettant de rapidement reperer le type de tache sur la carte Trello.
Parmis ces tags nous retrouvons:
- **Back** - Les taches representant demandant de la realisation cote Back
- **DevOps** - Les taches etant relies au DevOps
- **Documentation** - Les taches demandant de la realisation de documentation

Avant chaque Kick-Off vos taches vous seront assignes en ayant ete vu avec vous vos envies et besoins.

> PLD

Ce document est dans un premier temps present afin de garder une trace ecrite de l'avancee du projet et a declarer les taches etant prevues dans un sprint.

Le PLD se presente sous forme d'un tableau pour ce qui est des taches associees a realiser sous forme de User Story.

Une fois realisee vous etes libre d'associer le code couleur en fonction du niveau d'avancement, ce code couleur est:
- **Bleu** - A Faire
- **Jaune** - En cours
- **Vert fonce** - Termine, Sprint precedent
- **Vert clair** - Termine, Sprint en cours
- **Rouge** - Reporte ou annule

A la fin de ce document vous pouvez egalement retrouver des rapports d'avancement qui sont a remplir avec les taches realises a chaque etape de sprint.

---
## Pull Requests

> Bases du protocol de Merge

Pour pouvoir merge du code vers une branche, il est obligatoire d'utiliser le système de PR (Pull Request) afin de pouvoir échanger à propos du code à merge.

Plusieures règles viennent s'appliquer à celà:
- La personne ayant créer la PR ne peut approuver son propre code.
- Toute PR doit être validée et review par un ou des membre(s) de l'EIP étant dans votre pôle.
- La personne ayant créer la PR ne peut lancer le merge vers la branche de destination.

Ces règles sont là pour maintenir la qualitée du code ainsi que la compréhension des diffiultées rencontrées durant le développement.

> Merge une Feature à DEV

**ATTENTION**: Une branche de Feature ne peut pas à être directement faire l'objet d'une PR ou d'un merge directement vers PROD, dans le cas contraire les commits seront supprimés.

Dans cette section, vous pouvez retrouver les références pour les topics des sections suivantes:
- [Point de vue, créateur de la PR]()
- [Point de vue, reviewer de la PR]()

##### Point de vue, créateur de la PR

Une fois une feature finie, la branche est prête à être soumise à une PR vers la branche DEV.

Pour pouvoir merge une PR doit être crée.

Une Feature doit venir avec des tests unitaire testant la Feature, et la Feature doit pourvoir passer les tests unitaire écrits.

Une fois la PR faite, il y a 2 options:
- La PR peut être Approuvée
- La PR peut demander des changements

Dans la première situtation la PR sera donc merge par un membre de votre pôle comme expliqué précédement.

Dans le second cas, vous êtes libre de débattre des changements avec vos reviewer (de grande préférence sur la PR afin de garder une trace écrite).

##### Point de vue, reviewer de la PR

Une fois une PR faite, il faut review cette dernière.

La vérification d'une PR doit passer par plusieures étapes:
- Vérification de la compréhension et de la qualitée du code
- Vérification de la validitée des tests unitaire
- Vérification que la Feature passe les tests unitaires
- Vérification de l'accord de l'objectif de la Feature et de son résultat

Dans le cas où toute les vérifications sont validées la PR, elle peut être approuvée.

Dans le cas où il y a un ou des obstacles à la validation la PR doit faire l'objet d'une review expliquant précisement le refus afin que le developpeur puisse ajuster son code.

> Merge DEV vers PROD

Une fois une **version** finie et prête à être déployée, la branche est prête à être soumise à une PR vers la branche PROD.

La PR peut être crée par n'importe qui après approbation que la branche DEV représente une version déployable.

Toute PR vers PROD doit être accompagné de tests d'intégrations ou ajout à ses tests.

Une fois la PR faite, tous les membres du groupe doivent review la PR de la branche DEV.

Voici les vérification d'une PR destinée à être merge vers PROD:
- Vérification de la compréhension et de la qualitée du code
- Vérification de la validitée des tests unitaire sur les **Features** ajoutées
- Vérification que les **Features** passe les tests unitaires
- Vérification de l'intégritée du projet et de ses Features précédentes

Chaque membre doit approuver la PR afin d'être merge vers PROD.

Tout obstacle au déploiement du merge doit faire l'objet d'une review détaillée.

Une fois toutes ces tâches validées la PR peut être merge ver PROD.

---
## Communication

La communication au sein du pole Backend se realise sur le Discord officiel de SafeTel.

Il est recommande de creer un compte prevu uniquement au travail au lien suivant:
```
https://discord.com/
```

Dans ce serveur discord vous pourrez retrouver different channel dont le channel **back** ou vous pourrez communiquer librement.

Il n'est jamais une mauvaise idee de poser une question !