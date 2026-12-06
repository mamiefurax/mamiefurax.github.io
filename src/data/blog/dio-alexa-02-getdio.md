---
title: "Alexa et HomeBox DiO — épisode 2/3 : le cloud getdio.me"
description: "La migration de la Lambda vers l’API cloud DiO, l’authentification à renouveler, puis le retour au problème de continuité quand le service distant ne répond plus."
pubDatetime: 2026-12-06T00:00:00.000Z
tags:
  - alexa
  - dio
  - aws
  - iot
  - smarthome
---

> **Épisode 2 sur 3.** Dans le premier volet, Alexa passait par Lambda, SQS et un relais PHP sur NAS. En 2025, j’ai essayé de supprimer ce relais en faisant parler la Lambda directement au cloud DiO. Ici, je raconte ce que cette migration a résolu, ce qu’elle a compliqué et pourquoi la disparition du point de terminaison distant a relancé le projet.

[Relire l’épisode 1 : le relais SQS et NAS](https://mamiefurax.github.io/posts/dio-alexa-01-sqs).

## Passer du relais maison au proxy DiO

Le but de la deuxième architecture était simple : la HomeBox était déjà liée au service distant DiO, alors pourquoi maintenir en parallèle un NAS qui faisait relais ? La Lambda pouvait s’authentifier auprès de connect.getdio.me, demander l’inventaire puis transmettre une commande à la box via le proxy.

~~~text
Alexa ──► AWS Lambda ── HTTPS ──► proxy DiO ──► HomeBox
            │
            └── appels de connexion et renouvellement de session
~~~

Ce déplacement simplifiait le réseau domestique. Il n’était plus nécessaire de rendre l’API HTTP locale de la HomeBox joignable depuis Internet. En contrepartie, le code dépendait directement de la disponibilité du cloud DiO et de détails de session qui n’étaient pas documentés comme une API publique stable.

Les erreurs de 401 ont montré que le Bearer récupéré lors d’une session navigateur n’était pas une clé durable. Il fallait refaire la connexion et renouveler le jeton. L’intégration a donc suivi plusieurs étapes : jeton CSRF de la page de login, envoi des identifiants, lecture des valeurs de session dans le HTML, puis appel du point de renouvellement.

Ce travail a été utile, même si l’architecture n’a pas vécu longtemps : il a permis de séparer ce qui relevait de la skill Alexa, ce qui relevait de l’authentification DiO, et ce qui était réellement nécessaire pour piloter les appareils.

## Le cloud comme dépendance de continuité

À un moment ultérieur — le jour exact de mon constat n’est pas conservé dans les notes — le point de terminaison getdio.me n’a plus répondu comme auparavant. La HomeBox et ses appareils étaient toujours installés, mais la route distante utilisée pour les contrôler n’était plus disponible dans mes essais.

Cette expérience m’a fait revoir le problème. L’API cloud avait supprimé un composant local, mais elle avait déplacé la dépendance vers une infrastructure que je ne contrôlais pas. Quand le service n’était plus joignable, la Lambda ne pouvait plus transmettre les commandes et l’architecture s’arrêtait à cet endroit.

Des avis publiés sur Leroy Merlin témoignent d’expériences similaires, à des dates différentes. Un avis du 30 juin 2019 évoquait déjà des pannes du serveur et l’impossibilité de piloter les appareils depuis Internet ; un avis du 18 juin 2026 affirme que connect.getdio.me n’était plus accessible. Ce sont des témoignages individuels de clients, pas des communications officielles de l’entreprise. Ils ne suffisent ni à dater précisément l’arrêt du service ni à établir sa cause.

## La liquidation : un contexte, pas une preuve de causalité

Le contexte industriel a ensuite renforcé la question de la pérennité. Le rapport annuel d’AwoX indique que le groupe avait acquis Chacon le 21 septembre 2018 ; le rapport décrit notamment les marques Chacon et DiO. En avril 2026, VEOM Group a communiqué sur la conversion de sa procédure de redressement judiciaire en liquidation judiciaire. Le communiqué précise qu’aucune offre de reprise n’avait été formulée pour sa participation dans la filiale belge Chacon.

Il faut distinguer ces faits de la panne observée. La liquidation de VEOM Group et l’absence d’offre pour sa participation dans Chacon sont documentées. J’ai constaté l’indisponibilité du point de terminaison lors de mes essais, et les avis Leroy Merlin rapportent d’autres expériences. Je n’ai pas trouvé de source officielle disant que la liquidation a, à elle seule, provoqué l’arrêt de getdio.me, ni indiquant la date exacte de cet arrêt.

- [Rapport financier annuel AwoX 2018](https://www.veomgroup-bourse.com/images/ag/2019/AwoX-RFA-31122018.pdf#page=8)
- [Communiqués VEOM Group 2026, dont celui du 22 avril](https://www.actusnews.com/fr/veom-group/cp/2026)
- [Avis sur le pack connecté DiO chez Leroy Merlin](https://www.leroymerlin.fr/produits/pack-volets-roulants-connecte-dio-70573755.html)
- [Avis sur la HomeBox DiO chez Leroy Merlin](https://www.leroymerlin.fr/produits/box-connectee-homebox-dio-75892103.html)

La [fiche communautaire Homey de la Passerelle HomeBox DiO](https://homey.app/fr-fr/app/io.github.passerelledio.homebox/) montre qu’une partie de la communauté a aussi cherché des façons d’utiliser la HomeBox hors de l’ancien cloud. Elle illustre l’intérêt d’une continuité communautaire, sans constituer une annonce de l’entreprise ni la preuve d’une relation entre la liquidation et l’arrêt des serveurs.

## Quelles options restaient ?

J’ai évalué plusieurs voies : remplacer les équipements, utiliser une plateforme domotique locale, exposer l’API de la HomeBox, conserver un relais chez moi ou faire accepter à la box un serveur distant différent.

Ouvrir directement api.cgi sur Internet me semblait trop risqué. L’API locale n’utilise pas HTTPS et repose sur un X-Token ; publier son port aurait exposé une interface de commande sans la protection cryptographique que je voulais pour une intégration Alexa. Une redirection de port ou un tunnel vers cette API aurait toujours nécessité une couche d’authentification et de chiffrement soigneusement contrôlée.

La piste du relais domestique restait possible, mais elle reproduisait le problème du NAS à maintenir. La piste plus intéressante est apparue en regardant les réglages de la HomeBox : le serveur de contrôle à distance et le port virtuel pouvaient être modifiés. La box ouvrait donc elle-même une connexion sortante vers le cloud, notamment sur TCP/2408.

C’était le tournant. Plutôt que d’essayer de faire entrer la Lambda dans le réseau local, je pouvais étudier ce que la box envoyait sur sa connexion sortante, puis construire un serveur compatible avec le dialogue réellement utilisé. Il me fallait d’abord savoir si le flux était du TLS, du WebSocket ou du TCP propriétaire, puis retrouver les messages applicatifs.

### Repères chronologiques

- **21 septembre 2018** — AwoX acquiert Chacon, selon son rapport annuel 2018.
- **2025** — La Lambda est adaptée pour s’authentifier au proxy getdio.me ; le flux de renouvellement des jetons est exploré.
- **Jour exact non conservé** — Le service distant ne répond plus dans mes essais.
- **20 avril 2026** — Jugement de conversion en liquidation de VEOM Group ; le communiqué est publié le 22 avril.
- **18 juin 2026** — Un avis Leroy Merlin rapporte l’inaccessibilité de connect.getdio.me.
- **29 novembre–6 décembre 2026** — L’analyse du firmware et du trafic devient le sujet du troisième volet.

[Lire l’épisode 3, le dernier : reverse engineering de QHNP et broker OCI](https://mamiefurax.github.io/posts/alexa-dio-smarthome).

