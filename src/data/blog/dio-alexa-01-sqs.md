---
title: "Alexa et HomeBox DiO — épisode 1/3 : du relais SQS au cloud"
description: "En 2025, une première skill Alexa pilote les prises DiO grâce à Lambda, SQS et un relais PHP sur NAS. Le récit du problème de redémarrage qui a lancé la migration."
pubDatetime: 2026-12-06T00:00:00.000Z
tags:
  - alexa
  - dio
  - aws
  - iot
  - smarthome
---

> **Épisode 1 sur 3.** Cette série raconte, dans l’ordre, comment j’ai tenté de conserver le pilotage vocal de ma HomeBox DiO : d’abord un relais local, ensuite l’API cloud officielle, enfin un broker QHNP indépendant. Les notes de nos conversations situent les deux premières étapes en 2025, sans garder le jour exact de chaque échange ; je donne donc les dates à l’échelle de l’année plutôt que d’en inventer.

## Le point de départ : Alexa vers une box qui reste chez moi

La HomeBox DiO gérait déjà les prises et lumières de la maison. Les commandes locales continuaient à fonctionner, mais je voulais aussi les contrôler à la voix avec Alexa, depuis l’extérieur.

La première architecture associait une skill Alexa Smart Home v3, une fonction AWS Lambda, des files SQS et un petit relais PHP hébergé sur un NAS WD. La Lambda déposait les demandes dans une file ; le relais les récupérait et appelait l’API HTTP locale de la HomeBox, sur le réseau privé.

~~~text
Alexa
  │ directive Smart Home
  ▼
AWS Lambda ──► SQS ──► relais PHP sur le NAS
                            │ HTTP local
                            ▼
                       HomeBox DiO ──► prises
~~~

SQS séparait le traitement Alexa du réseau domestique. La Lambda n’avait pas à joindre directement la box : le relais, lui, était déjà sur le réseau local et pouvait appeler l’API de la HomeBox. Cette organisation fonctionnait tant que le NAS et le processus PHP restaient disponibles.

## La panne qui a révélé le point faible

Le problème est apparu après une coupure de courant. Le NAS redémarrait, mais le relais ne repartait pas automatiquement. La skill Alexa, la Lambda et les prises n’avaient pas disparu ; c’était le petit service qui faisait le pont entre le cloud AWS et le réseau local qui manquait.

On aurait pu corriger le démarrage du relais avec une tâche planifiée sur le NAS. C’était une piste raisonnable, mais elle maintenait une dépendance supplémentaire à la maison : un service à surveiller, à redémarrer et à remettre en route après une panne. Je cherchais une architecture où la HomeBox elle-même initierait la liaison distante.

À ce stade, le schéma avait une limite claire : Alexa ne pouvait pas atteindre une adresse privée du réseau domestique. Il fallait soit conserver un relais local, soit exposer un point d’accès à la maison, soit faire utiliser à la box un service distant qu’elle savait déjà joindre.

## Première tentative : parler directement au cloud DiO

En 2025, j’ai découvert l’API de proxy associée à connect.getdio.me. L’idée était de supprimer SQS et le relais PHP : la Lambda se connecterait au service DiO, obtiendrait un jeton, puis transmettrait les commandes par le proxy cloud.

~~~text
Alexa ──► Lambda AWS ── HTTPS ──► connect.getdio.me/api/proxy
                                      │
                                      ▼
                                  HomeBox DiO
~~~

Le premier code Lambda a repris les informations de requête que j’avais observées dans un appel HTTP de l’application DiO : jeton Bearer, X-Token et cookie de session. J’ai également repris la logique d’identification des appareils et des commandes d’allumage et d’extinction.

Les premiers échecs ont surtout appris à distinguer les couches d’authentification :

- une erreur de chargement dans le fichier JavaScript venait du mélange entre CommonJS et modules ES ; le fichier Lambda en .mjs devait exporter son handler avec la syntaxe ES ;
- un 401 portant sur le jeton Alexa ne venait pas du cloud DiO : il s’agissait du jeton statique utilisé pour sécuriser la skill ;
- le Bearer observé dans le navigateur expirait et ne pouvait pas servir de secret permanent dans la Lambda.

Il fallait donc comprendre le flux de connexion, pas seulement copier un en-tête HTTP.

## Automatiser la connexion, étape par étape

Le flux a été reconstruit à partir des réponses du site : récupérer la page de connexion, extraire le jeton CSRF, poster les identifiants, puis lire les informations de session nécessaires aux requêtes suivantes.

Une première expression régulière cherchait le champ CSRF avec un ordre d’attributs supposé. Le HTML réel plaçait les attributs différemment, donc le jeton n’était pas trouvé. La correction a été de repérer d’abord la balise input, puis d’en extraire la valeur quel que soit l’ordre des attributs.

Une autre hypothèse s’est révélée fausse : webappinit ne renvoyait pas directement le Bearer. L’inspection du HTML de la page d’accueil a fait apparaître des valeurs nommées box_token, refresh_token et user_id, ainsi qu’un point de terminaison de renouvellement. Ce sont les réponses réelles du site qui ont permis de corriger le modèle mental, pas le nom d’une fonction pris isolément.

J’ai aussi exploré une idée plus ambitieuse : utiliser la page de connexion DiO comme fournisseur OAuth pour Alexa. Un prototype d’autorisation, de callback et d’échange de jeton a été rédigé, mais il n’a pas été validé de bout en bout. Il ne faut donc pas le confondre avec la solution qui a réellement fonctionné.

## Ce que cette première étape m’a appris

La migration vers l’API officielle supprimait le relais domestique, mais ajoutait une nouvelle dépendance : l’accès au service DiO et à son mécanisme de connexion. Il fallait maintenir des jetons, gérer leur renouvellement et suivre un protocole d’authentification conçu pour l’application officielle.

L’architecture SQS et NAS avait un défaut opérationnel concret ; l’API cloud paraissait l’éliminer, mais elle ne supprimait pas la dépendance au fournisseur. La suite raconte cette deuxième phase et le moment où la disponibilité du cloud a forcé à envisager un remplacement.

### Repères chronologiques

- **2025** — La première version relie Alexa, Lambda, SQS, un relais PHP sur NAS et l’API locale de la HomeBox.
- **2025** — Après les problèmes de redémarrage du relais, la Lambda est adaptée pour parler au proxy cloud DiO.
- **Jour exact non conservé** — Le prototype OAuth fondé sur la connexion DiO reste non testé.

[Lire l’épisode 2 : la migration vers getdio.me et la dépendance au cloud](https://mamiefurax.github.io/posts/dio-alexa-02-getdio).

