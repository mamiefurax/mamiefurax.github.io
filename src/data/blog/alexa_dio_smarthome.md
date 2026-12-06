---
title: "Redonner une voix à ma box DIO : QHNP, OCI et Alexa"
description: "Retour détaillé sur la reconstruction du chemin cloud d’une HomeBox DIO : observation de QHNP, broker Docker sur OCI, DNS, mTLS et reconnexion d’une skill Alexa."
pubDatetime: 2026-12-06T00:00:00.000Z
tags:
  - alexa
  - iot
  - aws
  - dio
  - smarthome
  - oci
---

## Pourquoi remplacer le cloud ?

Je voulais continuer à piloter mes prises DIO avec Alexa sans ouvrir directement l’API HTTP locale de la HomeBox sur Internet et sans ajouter un connecteur à la maison. La box sait déjà maintenir une connexion sortante vers son service cloud : l’idée a donc été de remplacer ce point de terminaison et de faire transiter les commandes par cette connexion.

Le projet a commencé par une question simple : qu’envoie réellement la box au serveur cloud, et quelle réponse attend-elle ? Les captures réseau et l’export Ghidra ont fourni des indices, mais c’est le simulateur local qui a permis de valider le protocole en pratique.

## Architecture obtenue

La HomeBox ouvre une connexion TCP sortante vers le broker OCI. La Lambda, elle, appelle une API HTTPS protégée par certificat client. Le broker relie ces deux chemins.

~~~text
                  HTTPS + mTLS
Alexa ───────► AWS Lambda ───────────────────┐
                                               │
                                               ▼
                                  Caddy sur OCI, port 443
                                  vérifie le certificat client
                                               │
                                               ▼
                                  API HTTP privée du broker
                                               │
                             session TCP QHNP persistante
                                               │
                                               ▼
                                          HomeBox DIO
                                               │
                                               ▼
                                         prises DIO

DNS HomeBox : getdio.me / connect.getdio.me ─► CoreDNS OCI
Autres requêtes DNS de CoreDNS ──────────────► résolveurs publics
~~~

Il n’y a pas de connexion entrante depuis Internet vers la box. La HomeBox initie la session QHNP et la conserve ouverte ; une commande Alexa emprunte cette session dans le sens inverse.

## 1. Observer avant de deviner

Les échanges utiles passent sur TCP/2408 et utilisent des lignes de protocole commençant par QHNP/1.0. Les captures montrent des messages CONNECT, KEEP-ALIVE, API-REQUEST et API-RESPONSE. La box envoie aussi des requêtes QUERY, dont Weather, que le broker peut ignorer pour le pilotage des prises.

Les keep-alive applicatifs observés reviennent environ toutes les 25 secondes. Ce ne sont pas simplement les paquets TCP Keep-Alive de la pile réseau : ce sont des messages QHNP auxquels le serveur doit répondre pour garder la session active.

Les en-têtes sont séparés par CRLF et les corps sont délimités par Content-Length. Un détail a beaucoup compté : TCP est un flux d’octets, pas une suite de messages. Un appel de lecture peut contenir un message complet, une partie de message ou plusieurs messages regroupés. Le serveur doit donc reconstituer les trames à partir des en-têtes et de la longueur annoncée, au lieu de supposer qu’une lecture correspond à une requête.

Le simulateur PowerShell a d’abord répondu avec QHNP/1.0 OK à CONNECT et KEEP-ALIVE. Cela a supprimé les déconnexions répétées et confirmé que la box acceptait cette réponse minimale pour ces échanges.

## 2. Trouver la requête d’inventaire

Les premiers essais de getalldev seul, avec des terminaisons de ligne ajoutées au hasard, ne renvoyaient pas la liste des appareils. Une autre tentative a même produit une réponse NEW_TOKEN. Il fallait reproduire le corps attendu par l’API de la HomeBox et les en-têtes qui l’accompagnent.

La requête qui a fini par renvoyer les appareils était :

~~~text
QHNP/1.0 API-REQUEST
Message-ID: <identifiant-de-session>
X-Token: <identifiant-de-session>
Content-Length: <longueur-du-corps>

do=getalldev&level=front
~~~

Réutiliser le Message-ID de la session comme X-Token a été validé par la réponse réelle de la box. C’est une observation expérimentale du comportement du firmware, pas la preuve que cette valeur constitue une signature cryptographique.

La réponse API-RESPONSE contenait un JSON dont le champ devices était une chaîne structurée commençant par RAW$. Elle décrit d’abord les colonnes, puis les appareils sous forme de lignes séparées par des délimiteurs. La Lambda doit décoder cette structure pour fournir à Alexa un endpoint par appareil.

Pour allumer ou éteindre un appareil, le corps transmis sur QHNP suit la même forme de requête :

~~~text
do=sendcmd&devid=<identifiant-appareil>&cmd=1&level=front
~~~

Dans les essais avec la box, cmd=1 a allumé la prise et cmd=2 l’a éteinte. La réponse de la HomeBox a confirmé la réussite avec error égal à zéro et le message SUCCESS.

## 3. Construire le broker

Le broker a été réécrit en Node.js et empaqueté avec Docker Compose. Il héberge trois services :

- un broker QHNP qui accepte la session de la HomeBox, vérifie l’adresse source autorisée et la MAC attendue, puis conserve la session active ;
- CoreDNS, qui fait pointer les noms getdio.me et connect.getdio.me vers l’instance OCI pour la HomeBox ;
- Caddy, qui termine HTTPS et exige un certificat client mTLS avant de transmettre les requêtes à l’API du broker.

L’API privée expose trois routes : GET /health pour vérifier l’état de la session, GET /devices pour relire l’inventaire reçu, et POST /device/power pour demander un changement d’état. Le port HTTP interne du broker n’est pas publié sur Internet ; la Lambda y accède à travers Caddy.

Le corps de la commande peut être envoyé en JSON ou en formulaire. Pendant les essais PowerShell, le formulaire URL-encodé a fourni une réponse HTTP 200 et le résultat SUCCESS de la HomeBox. Cette validation a confirmé tout le chemin, de l’API HTTPS jusqu’à la prise.

## 4. Déployer sur OCI et régler les conteneurs

Le broker a été installé sur une VM ARM64 Oracle Linux avec Docker Engine et Compose. La configuration limite les ressources des conteneurs, utilise des systèmes de fichiers en lecture seule quand c’est possible, abandonne les capacités Linux inutiles et ne publie que les ports nécessaires.

Les ports ont des rôles distincts :

| Port | Usage |
| --- | --- |
| TCP/2408 | session QHNP de la HomeBox |
| UDP et TCP/53 | résolution DNS par CoreDNS |
| TCP/443 | API HTTPS mTLS pour la Lambda |
| TCP/22 | administration SSH, à limiter à l’adresse d’administration |

Deux problèmes Docker ont retardé le premier démarrage. Le réseau marqué internal empêchait les ports publiés d’être joignables depuis l’hôte ; le réseau applicatif a dû être rendu routable. CoreDNS, lancé sans privilèges, écoutait sur un port interne non privilégié, puis Docker publiait le port 53 de l’hôte. Caddy avait également besoin de volumes persistants pour ses répertoires de données et de configuration, car son système de fichiers racine était en lecture seule.

Les essais locaux sous Windows, Kiri et WSL2 ont montré que le DNS fonctionnait depuis certains conteneurs alors que Windows ou le réseau Ethernet ne recevait pas de réponse. Les vérifications séparées du chemin Windows–WSL, de Docker et du pare-feu ont évité d’attribuer trop tôt le problème au broker. Le déploiement OCI a ensuite permis de valider le chemin public indépendamment du réseau local.

## 5. Protéger l’API entre Lambda et OCI

Le transport QHNP de la HomeBox est en clair ; il ne fournit pas de chiffrement TLS. Pour ne pas exposer l’API de commande de la même façon, elle est accessible en HTTPS sur le port 443 avec authentification mutuelle TLS :

- la Lambda vérifie le certificat serveur signé par une autorité privée ;
- Caddy exige un certificat client signé par l’autorité client ;
- la clé privée du certificat client est stockée dans AWS Systems Manager Parameter Store en SecureString ;
- le rôle IAM de la Lambda ne reçoit que les droits nécessaires pour lire les paramètres mTLS ;
- le port HTTP interne du broker n’est pas exposé publiquement.

Le premier test vers l’adresse IP brute a échoué pendant la négociation TLS. Une adresse IP littérale ne fournit pas de nom SNI comme un nom DNS. L’API a donc été appelée avec un nom DNS de type <adresse-oci>.sslip.io, et le certificat serveur a été réémis avec ce nom dans son SAN DNS. Le test curl avec le certificat client a alors renvoyé connected: true.

Le nom sslip.io est pratique pour un essai sans domaine acheté, mais il dépend d’un service DNS tiers. Pour une installation durable, un domaine contrôlé par l’administrateur est préférable.

## 6. Rebrancher Alexa

L’ancienne Lambda parlait directement à l’API cloud DIO : elle gérait la connexion au compte, les jetons et les requêtes cloud. Elle a été adaptée pour appeler le broker OCI à la place.

À la découverte Alexa, la Lambda appelle GET /devices, décode la chaîne RAW$ et transforme chaque appareil en endpoint Alexa doté de PowerController. Pour une commande TurnOn ou TurnOff, elle appelle POST /device/power avec l’identifiant stable de l’appareil et l’état demandé. Le broker pousse ensuite sendcmd sur la session QHNP déjà ouverte, attend la réponse de la box et la renvoie à la Lambda.

Un test HTTPS avec certificat client a d’abord confirmé l’accès au broker. Un test de commande a ensuite reçu HTTP 200 et la réponse SUCCESS de la HomeBox. Enfin, la Lambda a pu être autorisée à lire les trois paramètres mTLS après ajout d’une policy IAM limitée à ces ressources.

## Ce que cette solution protège — et ce qu’elle ne protège pas

Le point le mieux protégé est désormais l’API HTTPS appelée par la Lambda : un client doit présenter le certificat mTLS, et la Lambda doit faire confiance à l’autorité qui a signé le certificat serveur. La clé privée du client n’est pas intégrée au code source.

Le lien QHNP entre la box et OCI reste cependant un protocole TCP en clair. La liste blanche d’IP limite les machines pouvant établir une connexion, et la vérification de la MAC attendue et du Message-ID évite certaines connexions accidentelles. Ces valeurs circulent dans le protocole et ne remplacent pas une authentification cryptographique. Elles n’empêchent pas, à elles seules, l’écoute ou la modification du trafic par un attaquant déjà placé sur le chemin réseau.

Il faut aussi surveiller l’adresse IPv4 publique de la maison : si elle change, la règle de liste blanche du broker doit être mise à jour. Le nom DNS utilisé pour l’API, les certificats, les paramètres SSM et les règles réseau doivent rester cohérents.

## Bilan

Le résultat n’est pas une implémentation complète de tous les services DIO. C’est un remplacement ciblé du chemin nécessaire aux prises : maintenir la connexion cloud de la HomeBox, découvrir les appareils, transmettre les commandes et répondre correctement aux keep-alive.

La progression s’est faite par petites preuves : répondre à CONNECT, stabiliser les keep-alive, obtenir l’inventaire, piloter une prise en local, déployer les services sur OCI, valider le mTLS, puis reconnecter la Lambda Alexa. Ce découpage a transformé un protocole opaque en un chemin de commande observable et vérifiable, tout en laissant clairement identifiée sa limite principale : QHNP lui-même n’est pas chiffré.
