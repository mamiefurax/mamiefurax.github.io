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

> **Épisode 2 sur 3.** Dans le premier volet, né pendant les vacances de Noël 2025, Alexa passait par Lambda, SQS et un relais PHP sur NAS. Pendant les vacances d’hiver, fin janvier et début février 2026, une coupure de courant a montré que ce relais ne repartait pas automatiquement. J’ai alors cherché une façon de m’en passer, avant de constater en juillet que les serveurs DiO n’étaient plus accessibles dans mes essais.

[Relire l’épisode 1 : le relais SQS et NAS](https://mamiefurax.github.io/posts/dio-alexa-01-sqs).

## La panne du NAS pendant les vacances d’hiver

Fin janvier ou début février 2026, une coupure de courant a interrompu le service. Au redémarrage, le NAS WD My Cloud revenait en ligne, mais le relais PHP ne repartait pas tout seul. J’ai cherché une façon de lancer et superviser durablement un service personnalisé au démarrage de ce modèle de NAS. Je n’ai pas trouvé de méthode simple et maintenable qui résolve le problème dans ma configuration.

Réparer le lancement automatique aurait pu suffire à court terme, mais cela laissait un service maison à maintenir. J’ai donc repris l’architecture : la HomeBox savait déjà initier une connexion vers le cloud DiO, tandis que le NAS et son relais étaient une dépendance supplémentaire. J’ai commencé à explorer l’API cloud officielle en vibe coding avec Claude, avec le même flux très manuel qu’en décembre : copier-coller, recherches, propositions à vérifier et essais successifs.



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

## Comprendre l’authentification plutôt que copier un jeton

Un Bearer aperçu dans une session de navigateur expirait ; il ne pouvait pas servir de valeur statique dans la Lambda. Il fallait suivre le flux de connexion : demander la page de login et son jeton CSRF, poster les identifiants, lire les valeurs de session puis renouveler le jeton avec le mécanisme prévu par le site.

La première expression régulière cherchait le champ CSRF avec un ordre d’attributs supposé. Le HTML réel présentait les attributs différemment ; le jeton n’était pas trouvé. La correction a consisté à repérer d’abord la balise input, puis à en extraire la valeur. Une autre hypothèse s’est révélée fausse : webappinit ne renvoyait pas directement le Bearer. L’inspection du HTML de la page d’accueil a fait apparaître box_token, refresh_token et user_id, ainsi qu’un point de terminaison de renouvellement.

J’ai également préparé un prototype OAuth qui utilisait la connexion DiO comme étape d’autorisation Alexa. Il n’a pas été validé de bout en bout ; je ne le présente donc pas comme une solution utilisable. À chaque étape, une erreur pouvait venir de l’authentification Alexa, du code Lambda ou du cloud DiO : il fallait les isoler au lieu de traiter tous les 401 de la même façon.

## Le cloud comme dépendance de continuité



En juillet 2026, j’ai constaté que les serveurs DiO ne répondaient plus dans mes essais. La HomeBox et ses appareils étaient toujours installés, mais la route distante utilisée pour les contrôler n’était plus disponible. La Lambda ne pouvait alors plus transmettre les commandes. J’ai mis le sujet de côté pendant quelques mois, avant de m’y replonger fin novembre.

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
- **Vacances de Noël 2025** — Première version de la skill Alexa avec Lambda, SQS et relais PHP sur le NAS.
- **Fin janvier–début février 2026** — Après une coupure de courant et le non-redémarrage du relais, recherche d’une solution sans le service PHP sur WD My Cloud et exploration du cloud DiO avec Claude.
- **20 avril 2026** — Jugement de conversion en liquidation de VEOM Group ; le communiqué est publié le 22 avril.
- **Juillet 2026** — Je constate que les serveurs DiO ne sont plus accessibles lors de mes essais.
- **18 juin 2026** — Un avis Leroy Merlin rapporte déjà l’inaccessibilité de connect.getdio.me à cette date.
- **Fin novembre–début décembre 2026** — Reprise du projet avec Codex : analyse du firmware et du trafic, puis broker OCI.

Les conversations de 2025/2026 dont je me sers ici ne conservent pas le jour précis des séances de vacances ; les périodes ci-dessus sont celles de mes notes.

[Lire l’épisode 3, le dernier : reverse engineering de QHNP et broker OCI](https://mamiefurax.github.io/posts/alexa-dio-smarthome).

