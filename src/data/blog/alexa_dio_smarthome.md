---
title: "Alexa et HomeBox DiO — épisode 3/3 : reverse engineering de QHNP et broker OCI"
description: "Troisième et dernier volet : retrouver QHNP dans le firmware et les trames TCP, construire un broker Docker sur OCI, sécuriser son API en mTLS et publier le code."
pubDatetime: 2026-12-06T00:00:00.000Z
tags:
  - alexa
  - iot
  - aws
  - dio
  - smarthome
  - oci
  - reverse-engineering
---

## Le troisième et dernier volet

Cet article clôt une série commencée pendant les vacances de Noël 2025 avec [le relais local SQS et NAS](https://mamiefurax.github.io/posts/dio-alexa-01-sqs), puis poursuivie pendant les vacances d’hiver, fin janvier et début février 2026, avec [l’exploration du cloud getdio.me](https://mamiefurax.github.io/posts/dio-alexa-02-getdio). Après avoir constaté l’indisponibilité des serveurs DiO en **juillet 2026**, j’ai laissé le sujet de côté quelques mois. Je l’ai repris fin novembre : les expériences de ce dernier volet se déroulent du **29 novembre au 6 décembre 2026**.

Le code du broker, de la skill Alexa et des services Docker est maintenant disponible dans le dépôt public **[mamiefurax/dio-homebox-bridge](https://github.com/mamiefurax/dio-homebox-bridge)**. Le but est de donner une base reproductible aux personnes qui se retrouvent sans service cloud pour leur HomeBox, afin qu’elles puissent tenter de garder leur matériel en service au lieu de tout remplacer, notamment lorsque le cloud disparaît dans un contexte de fragilité du fournisseur. Le récit distingue les observations sur le service des informations officielles sur la liquidation, sans prétendre établir un lien de causalité. Le dépôt contient aussi des guides pour tester localement, configurer OCI et contribuer.

## Pourquoi remplacer le cloud ?

Je voulais continuer à piloter mes prises DIO avec Alexa sans ouvrir directement l’API HTTP locale de la HomeBox sur Internet et sans ajouter de connecteur à la maison. La box sait déjà maintenir une connexion sortante vers son service cloud : l’idée a donc été de remplacer ce point de terminaison et de faire transiter les commandes par cette connexion.

Le déclencheur immédiat de cette troisième phase a été mon constat de **juillet 2026** : les serveurs DiO auxquels la HomeBox se connectait n’étaient plus accessibles dans mes essais. La box et les prises continuaient à fonctionner localement, mais le chemin cloud utilisé pour le pilotage distant ne répondait plus. Après quelques mois sans m’y replonger, j’ai repris le sujet fin novembre, avec l’objectif de comprendre le dialogue entre la box et son serveur plutôt que de remplacer le matériel.

Cette panne est survenue dans un contexte industriel qui explique pourquoi la pérennité du service était devenue incertaine. Le rapport annuel d’AwoX indique que le groupe avait acquis Chacon et commercialisait les gammes sous les marques Chacon et DiO. En avril 2026, VEOM Group a annoncé que le tribunal avait converti son redressement judiciaire en liquidation judiciaire ; le même communiqué indique qu’aucune offre de reprise n’avait été formulée pour sa participation dans la filiale belge Chacon. [Le rapport annuel d’AwoX](https://www.veomgroup-bourse.com/images/ag/2019/AwoX-RFA-31122018.pdf#page=7) et [le communiqué de VEOM Group du 22 avril 2026](https://www.veomgroup-bourse.com/communiques-de-presse/?ID=ACTUS-0-97746) documentent ce contexte d’entreprise.

Des avis publiés sur Leroy Merlin apportent aussi des témoignages datés. Sur la fiche d’un pack de volets DiO, un avis du 18 juin 2026 affirme que `connect.getdio.me` n’était plus accessible. La fiche de la HomeBox contient également des avis plus anciens, dont un de 2019 signalant des indisponibilités du service cloud. Ces avis documentent des expériences d’utilisateurs, pas une annonce de DiO ; l’affirmation qui relie l’arrêt du serveur à la liquidation reste celle du rédacteur de l’avis.

Il faut donc distinguer les niveaux de preuve : la liquidation de VEOM et l’absence d’offre pour sa participation dans Chacon sont documentées par VEOM ; l’indisponibilité que j’ai constatée et les problèmes décrits dans les avis sont des observations et témoignages. Je n’ai pas trouvé de communiqué officiel établissant que la liquidation a, à elle seule, déclenché l’arrêt des serveurs, ni précisant leur date d’arrêt. Une fiche communautaire Homey intitulée « Serveurs DiO fermés ? » confirme que d’autres utilisateurs ont adopté une solution ne dépendant plus de l’ancien cloud, mais ce n’est pas une annonce de l’entreprise. Ces témoignages Leroy Merlin et la [fiche Passerelle HomeBox DiO sur Homey](https://homey.app/fr-fr/app/io.github.passerelledio.homebox/) sont des indices complémentaires, pas des preuves officielles de causalité.

Il a fallu résoudre trois problèmes distincts : comprendre le protocole propriétaire utilisé par la box, reproduire sa session persistante, puis fournir à Alexa une API distante suffisamment protégée. La réponse n’est pas venue d’un seul outil. Ghidra a donné des indices statiques, Wireshark a montré le trafic réel, et un simulateur a permis de vérifier chaque hypothèse sur l’appareil.

Toute cette troisième phase — de l’analyse du firmware et du protocole QHNP jusqu’au broker OCI, à la sécurisation mTLS et au raccordement de la Lambda Alexa — a été menée en vibe coding dans Codex Desktop avec le modèle GPT‑6 Luna, réglé sur High. La première étape, pendant les vacances de Noël 2025, puis la recherche de la solution cloud pendant les vacances d’hiver 2026 avaient été réalisées avec Claude, dans un flux beaucoup plus manuel : recherches et copier-coller entre les conversations, les outils et le code, avec des réponses qui demandaient souvent beaucoup de vérifications. Cette fois, les MCP et les skills adaptés ont permis un travail mieux outillé et plus professionnel, directement autour des fichiers, du dépôt et des outils utilisés.\n\nLa méthode est restée expérimentale : formuler une hypothèse, examiner le firmware ou une capture, proposer une modification, puis la confronter aux réponses réelles de la HomeBox et aux tests du broker. Les manipulations sur l’équipement, les captures et les validations du déploiement ont fourni les vérifications concrètes ; le code proposé par un modèle n’était jamais pris comme preuve en lui-même.

Cette troisième phase s’est étalée sur environ une semaine, du 29 novembre au 6 décembre 2026. Les échanges ne constituent pas un relevé d’heures, mais en reconstituant les sessions, j’estime le temps actif de cette phase Codex à environ 20 à 30 heures, avec un point central autour de 25 heures. Cette fourchette inclut l’analyse, l’écriture et les corrections réalisées au fil des séances ; elle exclut les étapes précédentes menées avec Claude ainsi que les attentes passives pendant les installations, les déploiements ou les tests.

À titre de répartition indicative pour cette phase Codex, l’analyse firmware et la reconstruction du contrat QHNP représentent environ 6 à 9 heures ; l’analyse Wireshark, le simulateur PowerShell et les essais d’inventaire et de commande, 4 à 6 heures ; le broker et le dépannage Docker, Kiri, WSL2 et DNS local, 3 à 5 heures ; enfin, le déploiement OCI, les certificats, Caddy/mTLS et le raccordement Lambda/AWS, 5 à 8 heures. Ces postes se chevauchent parfois et leur somme ne vaut pas un chronométrage.

Sans cette co-construction avec Codex, j’estime que j’aurais probablement eu besoin de plusieurs semaines de sessions pour arriver au même résultat — peut-être trois à six semaines, voire davantage en découvrant les outils en cours de route. C’est un contre-factuel personnel, pas un temps mesuré : nous n’avons pas réalisé le même projet une seconde fois en solo.

La co-construction a surtout aidé à raccourcir les boucles entre hypothèse et vérification. Elle a permis de repérer des pièges qui auraient pu produire du code plausible mais faux : prendre une zone de données pour une fonction MIPS, confondre un ACK TCP avec une réponse QHNP, interpréter les lectures TCP comme des trames complètes, ou envoyer un corps API qui ne respecte pas le format attendu. Les captures, les réponses de la HomeBox et les journaux du broker ont servi à corriger ces erreurs au fur et à mesure.

La même démarche a rendu visibles plusieurs risques de sécurité : exposer directement l’API locale non chiffrée, accepter les commandes sans authentification, traiter le Message-ID comme une vraie signature, ou donner à la Lambda un accès trop large aux secrets AWS. Le résultat sépare le port QHNP de l’API HTTP, place cette dernière derrière HTTPS avec mTLS, et limite l’accès IAM aux paramètres nécessaires. Cela réduit certains risques, sans les supprimer : la liaison QHNP reste en clair, et une vérification d’adresse IP, de MAC ou de Message-ID n’est pas une protection cryptographique. La co-construction avec un modèle ne remplace donc ni une revue de sécurité indépendante ni un audit spécialisé.

## Architecture obtenue

La HomeBox ouvre une connexion TCP sortante vers le broker OCI. La Lambda appelle une API HTTPS protégée par certificat client. Le broker fait le lien entre ces deux chemins.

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

## 1. Partir du firmware complet, pas d’une fonction isolée

Le firmware analysé était la version 2.4.3. La première difficulté était de distinguer les zones de code, les chaînes et les données. Un extrait ciblé peut aider à explorer une adresse, mais il peut manquer ses appelants, ses tables ou le contexte mémoire qui donne du sens aux références. J’ai donc repris l’export HTML Ghidra du firmware complet après les premiers essais sur un slice backend.

Le désassemblage était de type MIPS : on y rencontre notamment les registres a0 à a3, v0, les instructions jal, lui, addiu et beq. La méthode a été de partir des chaînes qui décrivent les opérations et les trames, puis de remonter leurs références vers le code :

1. rechercher les chaînes dans la fenêtre Strings de Ghidra ;
2. demander les références vers une chaîne avec Show References To ;
3. ouvrir les fonctions appelantes dans le listing et le décompilateur ;
4. suivre les jal vers les sous-fonctions, leurs appelants et leurs callees ;
5. examiner les valeurs passées dans a0–a3, les résultats récupérés dans v0 et les accès aux buffers ;
6. comparer ce chemin statique aux octets réellement observés sur TCP.

Dans un appel MIPS, jal transfère l’exécution à une sous-fonction. Les instructions autour de l’appel et les valeurs préparées dans les registres servent à reconstruire les arguments. Ce n’est pas toujours suffisant pour donner immédiatement un nom métier à une fonction, mais cela permet de savoir si elle construit une chaîne, lit un buffer, compare une valeur ou distribue un traitement.

### Les chaînes qui ont donné la piste

L’export complet contient une table de chaînes particulièrement utile. Par exemple, autour de l’adresse 0x000D06E0, Ghidra expose les noms d’en-têtes X-Token, Content-Length et Message-ID. Une autre zone contient un format commençant par QHNP/1.0 et des libellés de journalisation TCPC, dont send packet, received N bytes, connected et disconnect.

On trouve aussi les noms de messages QHNP :

| Adresse dans l’export | Chaîne observée |
| --- | --- |
| 0x000D077C | QHNP/1.0 %s suivi de CRLF |\n| 0x000D0868 | CONNECT |
| 0x000D0870 | KEEP-ALIVE |
| 0x000D087C | API-REQUEST |
| 0x000D0888 | API-RESPONSE |
| 0x000D0898 | QUERY |
| 0x000D08A0 | ANSWER |
| 0x000D08A8 | OK |
| 0x000D08AC | ERROR |

Plus loin dans la table des commandes apparaissent sendcmd et getalldev. Cela a aidé à séparer deux couches qui se ressemblent dans les logs mais n’ont pas le même rôle : QHNP transporte le message entre la box et le cloud ; le corps de API-REQUEST demande ensuite une opération à l’API de la HomeBox.

La présence d’une chaîne seule ne prouve pas quelle fonction l’utilise ni quand elle est envoyée. La valeur de cette table vient de sa combinaison avec les xrefs et les captures réseau. Dans l’export, la séquence de réception TCP est aussi documentée par des messages TCPC et des erreurs bad header key/value, ce qui concorde avec un framing textuel analysant des en-têtes.

### Ne pas forcer une fonction là où Ghidra hésite

Une adresse, FUN_0d00d558, a d’abord semblé être une fonction intéressante parce qu’elle avait des références entrantes. Pourtant, les octets à cet emplacement ne formaient pas un désassemblage MIPS cohérent dans l’export utilisé. La traiter immédiatement comme « le parseur QHNP » aurait été une conclusion trop rapide : il pouvait s’agir de données, d’un recouvrement code/données ou d’un problème de mapping.

La bonne piste a été de revenir aux chaînes réellement présentes dans le firmware, puis de comparer leur rôle supposé aux trames. La leçon : un nom FUN_ généré automatiquement et quelques jal vers une adresse ne suffisent pas à établir le rôle d’une routine. Les frontières de fonctions, les références et le mapping mémoire doivent rester vérifiables.

## 2. Lire le flux TCP dans Wireshark

La capture portait sur le port TCP/2408. Dans Wireshark, le filtre d’affichage de départ était :

~~~text
tcp.port == 2408
~~~

Pour se concentrer sur les paquets contenant un corps TCP :

~~~text
tcp.port == 2408 && tcp.len > 0
~~~

Après avoir sélectionné un paquet du flux, Follow → TCP Stream permet d’afficher les deux sens dans une seule fenêtre. J’ai utilisé le texte brut pour reconnaître les lignes QHNP, puis la vue hexadécimale pour contrôler les octets et les fins de ligne CRLF. Le filtre tcp.stream eq N permet ensuite de ne garder que la connexion choisie. Pour repérer les fermetures et retransmissions, les filtres tcp.analysis.retransmission, tcp.flags.fin == 1 et tcp.flags.reset == 1 sont utiles.

La lecture des colonnes et des numéros de séquence a évité une confusion importante : un ACK TCP confirme que des octets sont arrivés à la pile TCP, mais ce n’est pas une réponse QHNP. Au début, le serveur simulacre recevait CONNECT et renvoyait parfois seulement un ACK TCP. La box attendait toujours une réponse applicative ; après deux tentatives de keep-alive sans le bon retour, elle finissait par fermer la connexion.

Il fallait également distinguer deux choses que Wireshark peut présenter comme des keep-alive :

- le keep-alive TCP, une sonde réseau de bas niveau, parfois affichée comme un paquet ACK avec un octet de séquence antérieur ;
- le message QHNP KEEP-ALIVE, qui possède une charge utile texte et appelle une réponse du protocole.

Les timestamps ont montré que les keep-alive applicatifs revenaient environ toutes les 25 secondes. Ce rythme a servi de repère pour vérifier que la session restait vivante après les essais de réponse.

Wireshark ne connaît pas forcément la sémantique du protocole propriétaire. Il montre les paquets TCP, les octets, les directions, les séquences, les ACK et les temps ; Follow TCP Stream aide à reconstituer le dialogue. C’est ensuite à l’analyseur de reconstruire les trames applicatives.

## 3. Reconstruire le framing QHNP

Le protocole utilise des lignes d’en-tête séparées par CRLF et une ligne vide avant le corps. Content-Length indique la taille du corps. Le TCP étant un flux, cette longueur s’applique au message logique, pas à un paquet Ethernet précis.

Le schéma d’une requête observée ressemble à ceci :

~~~text
QHNP/1.0 API-REQUEST

Message-ID: <identifiant-de-session>

X-Token: <valeur-de-session>

Content-Length: <nombre-d-octets>



do=getalldev&level=front
~~~

Dans le simulateur, les premiers essais avec le seul texte getalldev, avec CRLF ajouté au corps, ou avec un jeton incorrect n’ont pas rendu l’inventaire. Une tentative a reçu NEW_TOKEN. La forme qui a fonctionné était le corps d’API classique do=getalldev&level=front, sans CRLF final, avec X-Token reprenant le Message-ID de la session.

Cette valeur a été acceptée lors de nos essais. Nous l’avons traitée comme une valeur de session à recopier, mais rien ne démontre qu’elle soit une signature cryptographique ou un mécanisme anti-rejeu.

### Pourquoi les premiers logs semblaient tronqués

Le premier lecteur PowerShell affichait parfois un corps incomplet, par exemple un préfixe de la requête suivante. Ce n’était pas nécessairement une trame coupée sur le réseau : le code lisait le flux TCP en blocs, tandis que les frontières des lectures ne coïncident pas avec les frontières des messages. Le correctif a consisté à accumuler les octets, attendre l’en-tête complet, lire Content-Length, puis ne retirer du buffer que la trame complète.

Le broker Node.js applique ce principe : un buffer par session, un parseur d’en-têtes CRLF, une limite de taille pour les en-têtes et les corps, et une boucle qui traite toutes les trames complètes présentes dans le buffer. Un message incomplet reste en attente jusqu’à l’arrivée du segment TCP suivant.

~~~js
// Pseudocode du framing : attendre l’en-tête et le corps complet.
const endOfHeaders = buffer.indexOf("\r\n\r\n");
if (endOfHeaders < 0) return; // en-tête pas encore complet

const length = readContentLength(buffer.slice(0, endOfHeaders));
const frameEnd = endOfHeaders + 4 + length;
if (buffer.length < frameEnd) return; // corps pas encore complet

const frame = buffer.slice(0, frameEnd);
buffer = buffer.slice(frameEnd);
~~~

## 4. Confirmer l’inventaire et la commande sur la box

Une fois CONNECT acquitté par une réponse QHNP/1.0 OK, la box pouvait conserver sa session. Le serveur a ensuite envoyé la requête d’inventaire. La réponse API-RESPONSE contenait un JSON avec devices sous forme de chaîne RAW$ : une définition de colonnes suivie de lignes d’appareils. La Lambda devait parser cette structure pour présenter un endpoint Alexa par prise.

Pour allumer ou éteindre un appareil, le corps envoyé sur QHNP suit cette forme :

~~~text
do=sendcmd&devid=<identifiant-appareil>&cmd=1&level=front
~~~

Les essais ont montré cmd=1 pour allumer et cmd=2 pour éteindre. Le retour de la HomeBox a confirmé le succès par error égal à zéro et message SUCCESS. La météo reçue dans une requête QUERY n’était pas nécessaire au contrôle des prises ; le broker l’ignore.

## 5. Construire le broker et résoudre les problèmes Docker

Le broker a été réécrit en Node.js et empaqueté avec Docker Compose. Il héberge trois services :

- un broker QHNP qui accepte la session de la box, vérifie l’adresse source autorisée et la MAC attendue, puis conserve une seule session active ;
- CoreDNS, qui fait pointer getdio.me et connect.getdio.me vers OCI pour la HomeBox ;
- Caddy, qui termine HTTPS et exige un certificat client mTLS avant de transmettre les requêtes à l’API du broker.

L’API expose GET /health, GET /devices et POST /device/power. La Lambda ne peut pas accéder au port HTTP interne directement depuis Internet ; seul le frontal Caddy en HTTPS est publié.

Deux problèmes Docker ont retardé le premier démarrage. Le réseau marqué internal empêchait les ports publiés d’être joignables depuis l’hôte ; le réseau applicatif a dû être rendu routable. CoreDNS, exécuté sans privilèges, écoutait sur un port interne non privilégié, publié sur le port 53 de l’hôte. Caddy avait besoin de volumes persistants pour ses répertoires data et config, car son système de fichiers racine était en lecture seule.

Les essais sous Windows, Kiri et WSL2 ont montré que le DNS fonctionnait depuis certains conteneurs alors que Windows ou le réseau Ethernet ne recevait pas de réponse. En isolant le chemin Windows–WSL, Docker, les ports publiés et le pare-feu, on a évité de conclure trop vite que le broker était en faute. Le déploiement OCI a ensuite permis de valider le chemin public indépendamment du réseau local.

## 6. Protéger la liaison HTTP de la Lambda

La session QHNP de la HomeBox reste en TCP clair ; elle ne fournit pas de chiffrement TLS. Pour protéger l’API de commandes, elle est accessible en HTTPS sur le port 443 avec authentification mutuelle TLS :

- la Lambda vérifie le certificat serveur signé par une autorité privée ;
- Caddy exige un certificat client signé par l’autorité client ;
- le certificat client, sa clé privée et l’autorité serveur sont chargés depuis AWS Systems Manager Parameter Store en SecureString ;
- le rôle IAM de la Lambda est limité aux paramètres mTLS nécessaires ;
- le port HTTP interne du broker n’est pas exposé publiquement.

Le premier test curl vers l’adresse IP brute échouait pendant la négociation TLS. Avec une URL qui ne contient qu’une IP, le client n’envoie pas de nom DNS SNI. Nous avons choisi un nom de test de type nom-dns-lié-à-l-ip.sslip.io, puis réémis le certificat serveur avec ce nom dans le SAN DNS. Le test mTLS a alors renvoyé connected: true.

Le nom sslip.io est pratique pour un essai sans domaine acheté, mais dépend d’un service DNS tiers. Pour une installation durable, un domaine contrôlé par l’administrateur est préférable.

## 7. Raccorder la skill Alexa

L’ancienne Lambda parlait directement à l’API cloud DIO et gérait son flux de session. Elle a été adaptée pour appeler le broker OCI en HTTPS mTLS.

À la découverte Alexa, la Lambda appelle GET /devices, décode la chaîne RAW$ et transforme chaque appareil en endpoint Alexa doté de PowerController. Pour une directive TurnOn ou TurnOff, elle appelle POST /device/power avec l’identifiant stable de l’appareil et l’état demandé. Le broker transforme ce POST en API-REQUEST QHNP sur la session déjà ouverte, attend le retour de la box et le transmet à la Lambda.

La réponse HTTP 400 invalid_power_request rencontrée dans un des essais PowerShell a montré que le transport TLS était fonctionnel mais que le corps n’était pas interprété comme prévu. Le même essai en formulaire URL-encodé a renvoyé HTTP 200 et le résultat SUCCESS. La Lambda utilise ensuite un corps JSON explicite via Node.js.

L’ajout de la policy IAM a aussi demandé un ajustement : l’exécution de la Lambda échouait lorsqu’elle tentait de lire le nouveau paramètre server-ca. Une policy limitée aux trois paramètres mTLS a corrigé le refus ssm:GetParameter, sans donner à la fonction un accès général à tous les paramètres.

## Ce que l’analyse établit — et ce qu’elle n’établit pas

| Élément | Source de preuve | Conclusion |
| --- | --- | --- |
| La box parle QHNP sur TCP/2408 | export Ghidra et trames Wireshark | confirmé |
| Les noms CONNECT, KEEP-ALIVE, API-REQUEST et API-RESPONSE existent dans le firmware | table de chaînes Ghidra | confirmé |
| Les keep-alive applicatifs reviennent environ toutes les 25 s | timestamps des captures | observé sur les sessions testées |
| getalldev et sendcmd sont des opérations de l’API de la box | chaînes du firmware et essais en direct | confirmé |
| Message-ID réutilisé comme X-Token est accepté | réponse de la HomeBox pendant l’essai | confirmé pour ce firmware/configuration, sans preuve de signature cryptographique |
| QHNP fournit confidentialité ou intégrité cryptographique | aucune preuve dans ces captures | non établi |

Une chaîne statique indique qu’un format ou un mot existe, pas automatiquement comment toutes les branches du firmware l’utilisent. De même, la capture décrit les sessions observées, pas toutes les réponses possibles du serveur d’origine. Le projet est donc une implémentation ciblée et testée pour le fonctionnement des prises, pas une spécification complète du cloud DIO.

## Sources sur le contexte

- [Rapport financier annuel AwoX 2018](https://www.veomgroup-bourse.com/images/ag/2019/AwoX-RFA-31122018.pdf#page=7) : acquisition du groupe Chacon et présentation des marques Chacon et DiO.
- [Communiqué de VEOM Group du 22 avril 2026](https://www.veomgroup-bourse.com/communiques-de-presse/?ID=ACTUS-0-97746) : conversion en liquidation judiciaire et absence d’offre pour la participation dans Chacon.
- [Fiche communautaire Passerelle HomeBox DiO sur Homey](https://homey.app/fr-fr/app/io.github.passerelledio.homebox/) : décrit l’usage de la HomeBox sans dépendre des anciens serveurs cloud DiO ; source de corroboration, non officielle.
- [Avis Leroy Merlin sur un pack de volets roulants DiO](https://www.leroymerlin.fr/produits/pack-volets-roulants-connecte-dio-70573755.html) : avis du 18 juin 2026 signalant l’inaccessibilité de `connect.getdio.me` ; témoignage individuel.
- [Avis Leroy Merlin sur la HomeBox DiO](https://www.leroymerlin.fr/produits/box-connectee-homebox-dio-75892103.html) : avis de 2019 décrivant des indisponibilités du cloud ; contexte historique, distinct de l’arrêt observé en 2026.

## Une solution ouverte, hébergée sur OCI ou ailleurs

Le déploiement testé fonctionne actuellement sur ma VM Oracle Cloud Infrastructure de forme VM.Standard.A1.Flex, avec 1 OCPU et 6 Go de mémoire, dans les ressources que mon compte peut utiliser au titre de l’offre Always Free. La pile évite les services managés payants : Docker Compose lance le broker Node.js, CoreDNS et Caddy. Au moment du test, la Lambda appelle le broker par HTTPS avec un certificat client mTLS et la HomeBox maintient sa connexion QHNP sortante.

Cela décrit **ma configuration qui fonctionne**, pas une promesse de gratuité à vie ni la garantie que chaque compte pourra obtenir la même capacité dans chaque région. Les quotas, la disponibilité, les règles tarifaires et les options réseau d’OCI peuvent évoluer ; avant de reproduire le déploiement, il faut vérifier le coût prévu dans son propre compte et surveiller la facturation. L’absence de service managé payant ne supprime pas automatiquement tous les coûts possibles du fournisseur cloud.

Le dépôt reste portable : les mêmes sources Docker peuvent être adaptées à une VM ARM64 ou x86, à un serveur dédié ou à une machine bare metal toujours allumée. Il faut alors fournir une adresse accessible à la HomeBox, les règles réseau et DNS nécessaires, et un certificat TLS pour l’API utilisée par la Lambda. Dans tous les cas, le principe reste le même : la box ouvre la connexion QHNP ; l’API de commande n’est exposée qu’au travers du frontal HTTPS avec mTLS. Le port HTTP interne ne doit pas être publié sur Internet.

Le dépôt est indépendant de DiO, Chacon, VEOM, Amazon et Oracle. Les firmwares, exports Ghidra, captures, identifiants réels et clés privées n’y sont pas publiés. Les contributions utiles sont notamment des tests sur d’autres versions de HomeBox, la revue du parseur QHNP, la documentation des réponses observées et l’amélioration des instructions de déploiement.

## Bilan

Le résultat a été obtenu par triangulation : l’assembleur a révélé les formats et types de message présents dans le binaire ; Wireshark a établi leur ordre, leur cadence et les différences entre acquittements TCP et réponses QHNP ; le simulateur puis le broker ont vérifié les corps de requête par essais contrôlés.

La progression a été volontairement incrémentale : répondre à CONNECT, stabiliser KEEP-ALIVE, récupérer l’inventaire, envoyer une commande en local, déployer les services OCI, valider le mTLS, puis reconnecter la Lambda Alexa. La limite principale demeure visible : la liaison QHNP elle-même est en clair. Le mTLS protège l’accès de la Lambda à l’API du broker, mais ne chiffre pas le flux TCP de la HomeBox vers OCI.
