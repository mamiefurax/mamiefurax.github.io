---
title: "Alexa et HomeBox DiO — épisode 1/3 : la skill, SQS et le relais NAS"
description: "Pendant les vacances de Noël 2025, découverte des skills Alexa et création du relais SQS/PHP sur NAS pour piloter la HomeBox DiO."
pubDatetime: 2025-12-31T00:00:00.000Z
tags:
  - alexa
  - dio
  - aws
  - iot
  - smarthome
---

> **Épisode 1 sur 3.** L’histoire commence pendant les vacances de Noël 2025, continue pendant les vacances d’hiver 2026, puis reprend fin novembre 2026. Les notes donnent les périodes de vacances, mais pas les jours exacts des sessions.

## Le point de départ : Alexa vers une box qui reste chez moi

Pendant les vacances de Noël 2025, je voulais piloter ma HomeBox DiO avec Alexa. La HomeBox commandait déjà les prises et lumières de la maison, mais cette intégration n’était pas proposée directement dans Alexa. C’était mon premier vrai projet de skill Smart Home : comprendre le modèle de découverte et de contrôle Alexa, créer la Lambda dans AWS et relier les deux systèmes.

La première architecture associait une skill Alexa Smart Home v3, une fonction AWS Lambda, une file SQS et un relais PHP hébergé sur un NAS WD My Cloud. La Lambda déposait les demandes dans SQS ; le relais les récupérait et appelait l’API HTTP locale de la HomeBox, sur le réseau privé. Alexa pouvait ainsi découvrir les appareils et leur transmettre les directives d’allumage et d’extinction sans joindre directement le réseau domestique.

Cette première version a été construite en vibe coding avec Claude. Le rythme était très manuel : beaucoup de copier-coller entre conversations, documentation, console AWS et éditeur, puis des recherches pour vérifier les réponses. Les propositions aidaient à avancer, mais elles étaient souvent hasardeuses et demandaient des essais et corrections.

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

## Une première solution qui dépend encore du NAS

Le relais SQS a permis de relier une skill Alexa à une API locale sans exposer la HomeBox sur Internet. J’avais appris les bases d’une skill Smart Home, le cycle découverte/commande d’Alexa, le déploiement d’une Lambda et le passage des commandes par une file SQS.

Mais la disponibilité de l’ensemble dépendait toujours du NAS et de son processus PHP. Après une coupure de courant, il fallait que le relais reparte correctement. La limite n’était pas encore dans les prises ni dans Alexa : elle était dans la façon de lancer et maintenir le service à la maison.

## Ce que cette première étape m’a appris

Le relais SQS a permis de relier une skill Alexa à une API locale sans exposer la HomeBox sur Internet. J’ai découvert le modèle Smart Home d’Alexa, le cycle découverte/commande, le déploiement d’une Lambda et le passage des commandes par SQS.

Mais la disponibilité de l’ensemble dépendait toujours du NAS et de son processus PHP. Après une coupure de courant, il fallait que le relais reparte correctement. La limite n’était pas dans les prises ni dans Alexa : elle était dans la façon de lancer et maintenir le service à la maison.

Fin janvier ou début février 2026, pendant les vacances d’hiver, une coupure de courant a confirmé cette faiblesse. J’ai cherché comment lancer un service personnalisé automatiquement sur mon WD My Cloud, sans trouver de solution simple et maintenable pour mon modèle. L’épisode suivant raconte comment cette panne m’a conduit à explorer le cloud DiO.

### Repères chronologiques

- **Vacances de Noël 2025** — Première skill Alexa Smart Home, Lambda AWS, SQS et relais PHP sur NAS WD My Cloud.
- **Fin janvier–début février 2026** — Une coupure de courant révèle que le relais ne redémarre pas seul ; l’exploration d’une architecture différente commence dans l’épisode 2.

[Lire l’épisode 2 : la panne du relais et l’exploration du cloud DiO](https://mamiefurax.github.io/posts/dio-alexa-02-getdio).

