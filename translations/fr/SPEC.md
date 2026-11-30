# Spécification KORS

> Traduction française, non normative. Le texte de référence est la [version anglaise](../../SPEC.md) ; en cas d'écart, elle prévaut.

| | |
|---|---|
| **Version** | 0.2 (brouillon public) |
| **Date** | 30 novembre 2026 |
| **Auteur** | Sean Lamet, pour Dekrow |
| **Licence** | [CC BY 4.0](../../LICENSE) |
| **Source de référence** | https://github.com/dekrow-corp/kors |
| **Langue** | L'anglais est le texte normatif. Les traductions sont listées dans [translations/](../). |

## Statut de ce document

Ce document est la version 0.2 de la spécification KORS. Elle remplace la version 0.1 du 18 novembre 2026. C'est un brouillon : les cinq critères sont stables, leurs exigences détaillées peuvent encore évoluer avant la version 1.0. Chaque changement est tracé dans le [CHANGELOG](../../CHANGELOG.md). Les retours passent par les issues du dépôt de référence ; voir [CONTRIBUTING.md](../../CONTRIBUTING.md).

## 1. Objet et périmètre

KORS (Kernel for Operations and Resources System) désigne une propriété d'architecture d'un ensemble d'applications de gestion de production : MES, QMS, CMMS, DMS, PLM et toute application du niveau 3 ISA-95. Ce n'est ni un produit, ni une technologie, ni une marque.

Un système peut se dire KORS s'il satisfait les cinq critères de la section 4. Les cinq, pas quatre sur cinq.

KORS contraint la façon dont les applications sont construites, pour qu'elles n'aient jamais besoin d'être intégrées entre elles. Il ne décrit pas comment relier après coup des logiciels existants, comment collecter les données des machines, ni comment organiser un espace de données à l'échelle de l'usine. Ces problèmes ont leurs propres réponses, dont plusieurs sont citées en section 12.

Les sections 2 à 8 sont normatives. Les sections 9 à 14 sont informatives.

## 2. Langage de conformité

Les mots DOIT, NE DOIT PAS, DEVRAIT, NE DEVRAIT PAS et PEUT s'entendent au sens du BCP 14 ([RFC 2119], [RFC 8174]) (MUST, MUST NOT, SHOULD, SHOULD NOT, MAY), lorsqu'ils apparaissent en capitales et seulement dans ce cas.

Chaque exigence porte un identifiant stable (C1.1, C3.4, B2.3...). Les identifiants ne sont jamais réutilisés : une exigence retirée laisse un trou.

## 3. Définitions

- **Système** : l'ensemble des services, exploités ensemble pour une organisation, sur lequel porte une déclaration de conformité KORS.
- **Service** : unité déployable indépendamment qui porte une capacité métier (suivi des OF, gestion des non-conformités, maintenance...).
- **Propriétaire** : le seul service autorisé à modifier une donnée. Les autres la lisent ou la reçoivent.
- **Événement** : fait métier passé et immuable, publié par le service propriétaire ("OF démarré", "pièce rebutée", "machine à l'arrêt").
- **Contrat** : description publiée et versionnée d'un échange : schéma, sémantique et règles de compatibilité.
- **Vocabulaire commun** : ensemble des types et identifiants utilisés dans les contrats pour les entités partagées entre services.
- **Extension** : ajout nommé au vocabulaire commun, en général pour un secteur, qui ne modifie pas le socle.
- **Frontière** : point où un système qui n'est pas KORS échange avec un KORS.
- **Adaptateur** : service placé sur une frontière, qui traduit entre un système externe et le vocabulaire commun.
- **Binding** : façon nommée de satisfaire une ou plusieurs exigences avec un standard existant (section 8). Aucun binding n'est requis.
- **Manifeste** : la partie lisible par machine d'une déclaration de conformité (clause 7.6).
- **Client** : l'organisation dont le système gère la production et détient les données.
- **Éditeur** : l'organisation qui fournit un ou plusieurs services. Un système peut avoir plusieurs éditeurs, et le client peut être son propre éditeur.

## 4. Les cinq critères

### C1. Communication par événements

- **C1.1** Tout changement d'état métier utile hors du service DOIT être publié comme événement par son propriétaire.
- **C1.2** Chaque type d'événement DOIT être décrit par un contrat publié et versionné.
- **C1.3** Les lectures synchrones entre services sont permises. Un service NE DOIT PAS dépendre de la disponibilité d'un autre pour assurer sa fonction principale.
- **C1.4** La synchronisation par fichiers en lot entre services NE DOIT PAS être utilisée.
- **C1.5** Le transport n'est pas imposé (MQTT, NATS, Kafka, AMQP ou autre).
- **C1.6** Chaque événement DOIT porter au minimum : un identifiant unique, son type, la version de son contrat, l'heure à laquelle le fait s'est produit et l'identité du service qui le publie.
- **C1.7** Les consommateurs DEVRAIENT tolérer les événements dupliqués ou reçus dans le désordre. Les garanties de livraison offertes par un service DEVRAIENT figurer dans ses contrats.
- **C1.8** Chaque service DOIT documenter sa fonction principale et chaque dépendance synchrone qu'il a envers un autre service.

Note : C1.4 s'applique entre services. Un adaptateur (section 5) peut lire ou écrire des fichiers quand c'est la seule interface qu'offre un système externe ; ce qu'il échange avec les autres services, ce sont des événements.

Note : C1.8 est ce qui rend C1.3 testable. La fonction principale qu'un service déclare est celle qui doit survivre à l'arrêt d'un autre service, et les dépendances déclarées disent quels services arrêter.

### C2. Vocabulaire commun aux frontières

- **C2.1** Les contrats DOIVENT exprimer les entités partagées (équipement, matière et lot, personnel, ordre de fabrication, segment de process, non-conformité...) dans un vocabulaire commun.
- **C2.2** Ce vocabulaire DEVRAIT dériver d'ISA-95 / IEC 62264 (parties 2 et 4). Tout écart DOIT être documenté.
- **C2.3** Chaque service reste libre de son modèle interne et de sa persistance. Il NE DOIT PAS exister de base de données partagée entre services.
- **C2.4** Les identifiants des entités partagées DOIVENT être stables et non ambigus d'un service à l'autre.
- **C2.5** Des extensions sectorielles (EN 9100, IATF 16949...) PEUVENT enrichir le vocabulaire sous forme d'extensions nommées, sans modifier le socle.
- **C2.6** Le vocabulaire commun DOIT être publié sous une forme lisible par machine et versionnée, sous un espace de noms identifié par un URI. Tout écart au modèle dont il dérive DOIT être consigné dans cette forme publiée.

Note : C2.6 n'impose pas le format (section 6). L'URI de l'espace de noms identifie le vocabulaire ; il n'a pas à pointer vers un document.

### C3. Autonomie de chaque service

- **C3.1** Chaque service DOIT pouvoir être déployé, mis à jour et redémarré sans redéployer les autres.
- **C3.2** La panne d'un service NE DOIT PAS arrêter les autres. Le comportement dégradé DEVRAIT être documenté.
- **C3.3** Chaque service DOIT être propriétaire de ses données.
- **C3.4** Un changement incompatible de contrat DOIT donner lieu à une nouvelle version. L'ancienne DOIT rester servie pendant une période documentée.
- **C3.5** Les consommateurs DEVRAIENT ignorer les champs qu'ils ne connaissent pas, pour qu'un ajout compatible à un contrat ne les casse pas.

### C4. Modularité d'adoption

- **C4.1** Chaque service DOIT apporter une valeur utilisable seul.
- **C4.2** Ajouter un service NE DOIT PAS exiger de modifier les services existants : il s'abonne aux événements dont il a besoin.
- **C4.3** Retirer un service NE DOIT PAS casser les autres au-delà des fonctions qui en dépendent explicitement et de façon documentée.

### C5. Données ouvertes

- **C5.1** Le vocabulaire et les contrats DOIVENT être documentés et accessibles au client sans condition.
- **C5.2** Le client DOIT pouvoir exporter l'intégralité de ses données dans un format documenté, sans intervention de l'éditeur.
- **C5.3** Une API d'accès documentée DOIT exister. Au minimum, elle DOIT permettre à un client de découvrir les types du vocabulaire commun et de lire les entités partagées. Elle DEVRAIT suivre un standard ouvert quand il couvre le besoin ; le binding i3X (section 8) est une façon de le faire.
- **C5.4** Le système DOIT pouvoir être hébergé sur une infrastructure choisie par le client.
- **C5.5** La fin de la relation contractuelle, quelle qu'en soit la cause, NE DOIT PAS priver le client de ses données. L'export de C5.2 DOIT rester accessible après la fin du contrat : pendant une période documentée quand l'éditeur héberge le système, et sans limite de durée quand le client l'héberge.

Note : C5.3 ne dit pas quel service sert l'API. Dans un système sans base de données partagée (C2.3), chaque propriétaire peut servir ses propres données, ou un service dédié peut servir les données de plusieurs propriétaires. Dans les deux cas, le service qui sert l'API est un service comme un autre et satisfait C1 à C5.

Note : l'API de C5.3 peut servir moins que ce que le système a détenu au fil du temps, par exemple seulement les entités d'une période de rétention. Une telle limite fait partie de la documentation de l'API. L'export de C5.2 n'a pas cette limite : il couvre toutes les données.

## 5. La frontière

Un KORS vit rarement seul : l'usine a un ERP, des machines, parfois un historian ou un PLM existant. Ces systèmes ne sont pas KORS et n'ont pas à l'être.

- Un système externe s'intègre par un **adaptateur** dédié, qui traduit ses données vers le vocabulaire commun et inversement (couche anti-corruption).
- L'adaptateur est un service comme un autre : il DOIT respecter C1 à C5.
- Un UNS existant PEUT servir de transport ou de source. Un KORS PEUT publier vers un UNS.
- La promesse exacte : **rien à intégrer entre services KORS, une seule frontière à maintenir par système externe.**

## 6. Ce que KORS n'exige pas

- Une technologie, un broker, un langage, un cloud, un fournisseur d'identité ou un orchestrateur particulier.
- Un éditeur unique : deux services de deux éditeurs différents peuvent former un KORS.
- Que le code des services soit open source. Seules les données, le vocabulaire et les contrats doivent être ouverts.
- La présence d'un UNS.
- Un format particulier de description des contrats. CloudEvents, AsyncAPI, Protocol Buffers, JSON Schema ou tout autre format documenté convient.
- Un format particulier pour le vocabulaire commun. JSON Schema, Protocol Buffers ou tout autre format documenté et lisible par machine convient.
- Un binding, quel qu'il soit (section 8). Un système est conforme avec ou sans.

## 7. Conformité

- **7.1** Un système est conforme à une version donnée de cette spécification s'il satisfait toutes les exigences DOIT et NE DOIT PAS des sections 4 et 5. Il n'y a pas de conformité partielle : un système qui satisfait quatre critères sur cinq n'est pas KORS.
- **7.2** Une exigence exprimée avec DEVRAIT ne peut rester non satisfaite que si l'écart et sa raison sont documentés.
- **7.3** Une déclaration de conformité DOIT indiquer la version de la spécification, le périmètre de la déclaration (quels services, quel déploiement) et l'endroit où consulter les preuves de la section 9.
- **7.4** La conformité est déclarative. Cette spécification ne définit ni organisme de certification ni label. Une déclaration NE DOIT PAS affirmer ou laisser entendre qu'elle a été vérifiée ou approuvée par les auteurs de cette spécification.
- **7.5** La conformité est une propriété d'un système déployé, pas d'un produit isolé. Un produit seul peut être dit "conçu pour KORS" s'il satisfait toutes les exigences qui s'appliquent à un service individuel.
- **7.6** Une déclaration de conformité DOIT être accompagnée d'un manifeste lisible par machine. Le manifeste DOIT être conforme au schéma JSON Schema [JSONSCHEMA] publié dans le dépôt de référence pour la version déclarée : [schemas/kors-conformance.schema.json](../../schemas/kors-conformance.schema.json).
- **7.7** Le manifeste DOIT lister chaque binding revendiqué (section 8). Un binding qui n'est pas listé n'est pas revendiqué.

Le manifeste ne change pas la clause 7.4. La conformité reste déclarative : un manifeste qui valide contre le schéma est bien formé, pas vérifié.

Un modèle de déclaration de conformité se trouve dans [CONFORMANCE.md](../../CONFORMANCE.md).

## 8. Bindings

Plusieurs exigences de la section 4 peuvent être satisfaites avec un standard qui existe déjà. Un binding dit comment, assez précisément pour qu'un tiers puisse le vérifier.

### B1. Les bindings en général

- **B1.1** Un binding est une façon nommée de satisfaire une ou plusieurs exigences de la section 4 avec un standard existant. Il indique les exigences qu'il couvre et la version du standard qu'il vise. Ses règles sont versionnées avec cette spécification.
- **B1.2** Aucun binding n'est requis. Un système est conforme à cette spécification avec ou sans binding, et PEUT satisfaire les mêmes exigences par d'autres moyens.
- **B1.3** Un système qui revendique un binding DOIT satisfaire toutes les règles DOIT et NE DOIT PAS de ce binding. La clause 7.2 s'applique à ses règles DEVRAIT.
- **B1.4** Un binding ajoute des règles. Il ne retire ni n'assouplit jamais une exigence des sections 4 et 5.
- **B1.5** Seuls les bindings définis dans cette section peuvent être revendiqués. Utiliser un standard sans revendiquer son binding est toujours permis et ne demande aucune déclaration.

Cette version définit deux bindings :

| Binding | Nom | Couvre | Standard visé |
|---|---|---|---|
| Binding CloudEvents | `cloudevents` | C1.6 | CloudEvents 1.0 [CLOUDEVENTS] |
| Binding i3X | `i3x` | C5.3 | i3X 1.0 [I3X] |

### B2. Binding CloudEvents

CloudEvents définit un ensemble commun d'attributs de contexte qui décrivent un événement indépendamment de sa charge utile. Ce binding s'en sert pour porter les cinq champs qu'exige C1.6.

- **B2.1** Tout événement publié par un service du système DOIT être un CloudEvent valide de version 1.0. La sérialisation et le transport restent libres (C1.5).
- **B2.2** Les cinq champs de C1.6 DOIVENT être portés par les attributs de contexte CloudEvents comme suit :

| Champ exigé par C1.6 | Attribut CloudEvents | Règle |
|---|---|---|
| Identifiant unique | `id`, avec `source` | CloudEvents exige que la paire `source` + `id` soit unique pour chaque événement distinct. Cette paire est l'identifiant unique de l'événement. |
| Type | `type` | Le type nommé dans le contrat de l'événement (C1.2). |
| Version du contrat | `dataschema` | B2.3 |
| Heure à laquelle le fait s'est produit | `time` | B2.4 |
| Identité du service qui publie | `source` | B2.5 |

- **B2.3** `dataschema` est optionnel dans CloudEvents. Avec ce binding, il DOIT être présent. Sa valeur DOIT être un URI qui identifie le contrat de l'événement à une version donnée : deux versions d'un contrat NE DOIVENT PAS partager le même URI `dataschema`. La version PEUT aussi figurer dans `type`.
- **B2.4** `time` est optionnel dans CloudEvents. Avec ce binding, il DOIT être présent, et il DOIT être l'heure à laquelle le fait s'est produit, pas l'heure de publication de l'événement. CloudEvents laisse un producteur se rabattre sur une autre heure quand celle du fait ne peut pas être déterminée ; ce binding ne le permet pas.
- **B2.5** `source` DOIT identifier le service qui publie. Deux services NE DOIVENT PAS publier sous le même `source`. Un service qui publie sous plusieurs valeurs de `source` DOIT les documenter. Un URI absolu DEVRAIT être utilisé.

Note : CloudEvents permet qu'un événement renvoyé garde son `id`, et qu'un consommateur traite comme doublons deux événements de mêmes `source` et `id`. C'est le mécanisme sur lequel s'appuie C1.7.

### B3. Binding i3X

i3X est une API HTTP et JSON par laquelle un client explore un espace d'adressage (espaces de noms, types d'objets décrits en JSON Schema, types de relations et objets), lit les valeurs courantes et historiques des objets, s'abonne à leurs changements et, quand le serveur le permet, écrit des valeurs. Ce binding s'en sert comme API d'accès exigée par C5.3.

- **B3.1** Le système DOIT exposer un serveur i3X qui satisfait toutes les exigences qu'i3X 1.0 impose aux serveurs.
- **B3.2** L'espace de noms du vocabulaire commun (C2.6) DOIT être exposé comme un Namespace i3X de même URI. Les types d'une extension nommée (C2.5) DOIVENT être exposés dans un Namespace qui leur est propre.
- **B3.3** Chaque type du vocabulaire commun DOIT être exposé comme un Object Type i3X dans ce Namespace. i3X exige que les schémas des Object Types soient exprimés en JSON Schema : quand le vocabulaire est publié dans un autre format, la correspondance entre les deux DOIT être documentée.
- **B3.4** Chaque entité partagée que l'API sert au titre de C5.3 DOIT être exposée comme un Object i3X dont le type est l'Object Type correspondant.
- **B3.5** L'elementId d'un tel Object DOIT être dérivé de l'identifiant de l'entité (C2.4) par une règle documentée. La règle DOIT être déterministe et réversible : la même entité a toujours le même elementId, et l'identifiant de l'entité peut en être retrouvé.
- **B3.6** L'horodatage de la valeur d'un Object DEVRAIT être l'heure du fait (C1.6) du dernier événement reflété dans cette valeur.
- **B3.7** Les références entre entités partagées DEVRAIENT être exposées comme des relations i3X.
- **B3.8** Un service qui expose un serveur i3X pour des données dont il n'est pas propriétaire est un service comme un autre : il DOIT satisfaire C1 à C5. En particulier, il NE DOIT PAS lire la base de données d'un autre service (C2.3). Il DEVRAIT construire les données qu'il sert à partir des événements des autres services plutôt que par des appels synchrones vers eux. Quand il les appelle, C1.3 et C1.8 s'appliquent : les appels sont documentés, et le serveur continue de répondre quand les services qu'il appelle sont arrêtés.
- **B3.9** Les méthodes Update d'i3X sont optionnelles dans i3X et ne font pas partie de ce binding. Quand elles sont offertes, seul le propriétaire modifie la donnée (C3.3) : un service qui les expose pour des données dont il n'est pas propriétaire DOIT transmettre chaque écriture au propriétaire.

Note sur B3.1 : dans i3X 1.0, un serveur prend en charge toutes les méthodes d'exploration, la lecture des valeurs courantes, le point d'accès à l'historique et les abonnements avec le mode de livraison sync. L'écriture de valeurs et le mode de livraison en flux sont optionnels. Un serveur dont la plateforme ne conserve pas d'historique est quand même censé répondre sur le point d'accès à l'historique, avec une qualité qui dit qu'il n'y a pas de donnée.

Note sur B3.5 : i3X exige qu'un elementId soit unique dans tout l'espace d'adressage d'un serveur, types compris. Les identifiants de C2.4 peuvent n'être uniques qu'au sein d'un type d'entité. D'où une règle plutôt qu'une égalité. Quand les identifiants sont déjà uniques dans tout le système, la règle peut être l'identité.

Note sur B3.8 : chaque propriétaire peut exposer un serveur i3X pour ses propres données, ou un service dédié peut exposer un seul serveur pour les données de plusieurs propriétaires. Le second cas est une façade, et B3.8 est écrite pour lui. Quand plusieurs serveurs sont exposés, B3.1 à B3.7 s'appliquent à chacun pour les données qu'il sert.

Ce que ce binding ne couvre pas. i3X modélise des objets et leurs valeurs. Il ne modélise ni commandes ni transactions métier : démarrer un ordre de fabrication ou clore une non-conformité, ce n'est pas écrire une valeur. Le binding couvre donc l'accès aux données, qui est ce que demande C5.3, et non toute l'API d'un service. Il ne remplace pas les événements de C1 : un abonnement i3X dit à un client qu'une valeur a changé ; ce n'est pas un événement métier publié selon un contrat. Il ne remplace pas l'export de C5.2.

## 9. Liste de contrôle

| # | Question | Preuve attendue |
|---|---|---|
| C1 | Les changements d'état sont-ils publiés par leur propriétaire ? | Liste des contrats d'événements publiés et versionnés |
| C1 | La fonction principale de chaque service est-elle énoncée, avec ses dépendances synchrones ? | Pour chaque service, sa fonction principale documentée et la liste de ses dépendances synchrones envers d'autres services |
| C1 | Un service fonctionne-t-il quand un autre est arrêté ? | Test : arrêter un service, vérifier que les autres assurent leur fonction principale documentée |
| C1 | Peut-on identifier un événement et remonter à sa source ? | Exemples d'événements montrant identifiant, type, version de contrat, heure du fait et service émetteur |
| C2 | Les contrats référencent-ils un vocabulaire commun documenté ? | Vocabulaire publié, écarts à ISA-95 listés |
| C2 | Un programme peut-il lire le vocabulaire ? | Vocabulaire publié sous une forme lisible par machine, avec sa version et l'URI de son espace de noms ; écarts consignés dans cette même forme |
| C2 | Existe-t-il une base partagée entre services ? | Schéma de déploiement : une base par service |
| C3 | Peut-on mettre à jour un service seul ? | Procédure de mise à jour d'un service sans redéploiement des autres |
| C3 | Que se passe-t-il quand un contrat change ? | Politique de versionnement et durée de support |
| C4 | Chaque service est-il utilisable seul ? | Démonstration d'un service déployé isolément |
| C4 | Ajouter un service oblige-t-il à modifier les autres ? | Ajout d'un service par simple abonnement |
| C5 | Le client peut-il tout exporter seul ? | Export complet documenté, exécutable sans l'éditeur |
| C5 | Un client peut-il découvrir le vocabulaire et lire les entités partagées par une API ? | Documentation de l'API ; une session enregistrée qui liste les types du vocabulaire et lit des entités partagées |
| C5 | Le client choisit-il l'hébergement ? | Installation documentée sur une infrastructure tierce |
| C5 | Que deviennent les données quand le client part ? | Clauses contractuelles et procédure d'export qui restent valables après la fin du contrat, avec la période documentée quand l'éditeur héberge |
| B2 | Si le binding CloudEvents est revendiqué : les événements le suivent-ils ? | Exemples d'événements qui sont des CloudEvents 1.0 valides et portent `dataschema`, `time` et `source` comme l'exige B2 |
| B3 | Si le binding i3X est revendiqué : le serveur le suit-il ? | Rapport de la suite de tests de conformité i3X sur le serveur ; espace de noms du vocabulaire et ses types visibles sur le serveur ; règle documentée des elementId |
| 7.6 | La déclaration est-elle accompagnée d'un manifeste ? | Manifeste qui valide contre le schéma publié et liste les bindings revendiqués |

## 10. Exemples

- **Coche les cinq** : un MES et un QMS de deux éditeurs différents. Chacun a sa base, publie ses événements selon des contrats versionnés en vocabulaire ISA-95, et propose un export complet. Le QMS réagit à "pièce rebutée" sans que le MES le connaisse. L'ERP est raccordé par un adaptateur. La déclaration de conformité est accompagnée d'un manifeste qui liste le MES, le QMS et l'adaptateur.
- **Ne coche pas (2 sur 5 au mieux)** : un MES monolithique branché sur un UNS. La donnée circule (C1 partiel, C5 possible), mais le vocabulaire se limite à une hiérarchie de topics (C2 non), et les fonctions ne se déploient pas séparément (C3 et C4 non).
- **Ne coche pas** : une suite "modulaire" d'un seul éditeur dont les modules partagent une base de données. Modularité commerciale (C4 en apparence), mais C2.3 et C3 violés.
- **Ne coche pas** : un MES monolithique qui expose une API i3X. Ses données se lisent de façon standard (C5.3), mais rien n'est publié comme événement (C1 non) et les fonctions ne se déploient pas séparément (C3 et C4 non). Un binding est une façon de satisfaire une exigence, pas un substitut aux critères.

## 11. Justification

### 11.1 KORS et l'Unified Namespace

Un UNS est un espace de noms unique, en général un broker MQTT organisé selon la hiérarchie ISA-95, où chaque système de l'usine publie et lit. C'est devenu la référence pour connecter machines, capteurs et systèmes existants. Il ne dit rien sur la façon dont les applications sont faites : on peut y brancher un ERP monolithique, un MES fermé et un tableur. La donnée circulera ; les applications resteront ce qu'elles sont.

KORS pose la contrainte un cran plus haut, sur les applications elles-mêmes. Un UNS peut servir de transport à un KORS. L'inverse n'a pas de sens.

> L'UNS répond à "comment je rassemble mes données". KORS répond à "comment je construis des outils de production qui n'ont jamais besoin d'être intégrés entre eux".

### 11.2 KORS et i3X

i3X est une API commune, définie par le CESMII, pour accéder à une plateforme de données de production contextualisées. Un client explore des espaces de noms, des types d'objets, des types de relations et des objets, lit des valeurs courantes et historiques, et s'abonne aux changements. Son but est la portabilité : une application écrite pour une plateforme fonctionne sur une autre.

i3X décrit comment la donnée se lit une fois qu'une plateforme la détient. Il ne dit rien sur la façon dont sont construites les applications qui produisent cette donnée : quel service est propriétaire de quelle donnée, comment les services se disent ce qui s'est passé, s'ils peuvent être déployés et remplacés séparément, si le client peut exporter ses données et choisir son hébergement. Un MES monolithique peut exposer i3X et rester un monolithe.

Les deux sont complémentaires. KORS contraint la façon dont les applications de niveau 3 sont construites ; i3X standardise la façon dont leurs données se lisent. Un KORS peut exposer i3X, et la section 8 dit comment. i3X seul ne fait pas un KORS.

> L'UNS répond à "comment je rassemble mes données". i3X répond à "comment une application lit ces données de la même façon sur toutes les plateformes". KORS répond à "comment je construis des outils de production qui n'ont jamais besoin d'être intégrés entre eux".

### 11.3 Pourquoi un nom

Tous les éditeurs disent déjà "modulaire" et "ouvert", et ces mots n'engagent à rien. Un nom précis, avec cinq critères qu'un tiers peut vérifier, engage : un système les coche ou ne les coche pas.

N'importe qui peut construire un KORS et le dire. C'est voulu. Le nom a vocation à devenir une référence partagée, comme "UNS" ou "MES composable" le sont devenus, pas une marque qu'on défend devant un tribunal.

## 12. Travaux voisins et ce que KORS leur doit

Aucune des propriétés exigées par KORS n'est nouvelle prise isolément. Chacune a un nom et une communauté qui la porte depuis des années.

- **ISA-95 / IEC 62264** [IEC62264] : le vocabulaire (parties 2 et 4) et le modèle d'échanges pub/sub et requête/réponse (partie 6, Messaging Service Model). B2MML en est l'implémentation XML.
- **UNS (Unified Namespace)**, terme popularisé par Walker Reynolds : la diffusion d'événements à toute l'entreprise, et la preuve qu'un concept sans produit peut s'imposer.
- **Asset Administration Shell et VDI/VDE 2193** [IEC63278] [VDI2193] : l'idée d'un langage commun fait d'un vocabulaire, d'une structure de message et de protocoles d'interaction.
- **Eclipse Arrowhead** [ARROWHEAD] : le socle minimal obligatoire par lequel des systèmes autonomes se trouvent et coopèrent.
- **PROSA et les architectures holoniques** [PROSA] : des entités de production autonomes qui coopèrent par messages.
- **Composable MES et Packaged Business Capabilities** : la décomposition d'une application de production en capacités déployables séparément, sur un modèle de données canonique.
- **Domain-Driven Design** [DDD] : le langage publié aux frontières, le contexte borné et la couche anti-corruption.
- **Self-Contained Systems et microservices** [SCS] : des unités autonomes sans base partagée, qui privilégient la communication asynchrone.
- **MACH** [MACH] : un label d'architecture défini par une courte liste de principes plutôt que par un produit.
- **O-PAS** [OPAS] : la méthode, avec des exigences normatives et une conformité vérifiable.
- **i3X** [I3X] : une API commune d'accès aux données de production contextualisées, publiée avec une suite de tests de conformité exécutable. KORS s'en sert comme binding optionnel (section 8).
- **CloudEvents et AsyncAPI** [CLOUDEVENTS] [ASYNCAPI] : des façons neutres de décrire l'enveloppe des événements et les contrats événementiels. KORS se sert de CloudEvents comme binding optionnel (section 8).
- **Règlement (UE) 2023/2854 (Data Act)** [DATAACT] : l'expression légale du droit du client à accéder à ses données, à les exporter et à les déplacer.

Ce que KORS ajoute : l'obligation de réunir ces propriétés au niveau des applications de production, un nom pour cette réunion, et une définition qu'un tiers peut vérifier.

## 13. Sécurité et sûreté

Cette spécification ne définit pas de mécanisme de sécurité. Ouvrir les contrats et les données (C5) ne veut pas dire ouvrir l'accès : l'authentification, l'autorisation par contrat, la segmentation réseau entre IT et OT et la protection des données personnelles restent à la charge de chaque implémentation et des réglementations qui s'y appliquent. Un KORS ne remplace pas les fonctions de sécurité des machines et des systèmes de contrôle-commande.

## 14. Questions ouvertes

- **Socle minimal du vocabulaire** : quelles entités ISA-95 sont obligatoires ? Proposition : équipement, matière et lot, personnel, ordre de fabrication, segment de process, non-conformité. C2.6 dit sous quelle forme un vocabulaire est publié, pas ce qu'il contient. Un socle de référence est prévu comme publication séparée.
- **Usage d'ISA-95** : la spécification cite les concepts et les parties de la norme sans en reproduire le texte.
- **Suite de tests** : le manifeste rend une déclaration lisible par un programme, pas vérifiée par un programme. Une suite de tests automatisable, comme celle qu'i3X publie pour son API, reste à définir.
- **Registre des extensions** : où publier les extensions sectorielles nommées (C2.5) et comment garantir l'unicité de leurs noms.
- **Registre des bindings** : les bindings sont pour l'instant définis dans ce document. Où publier les suivants, et comment garantir l'unicité de leurs noms et de leurs versions, reste ouvert.
- **Autres bindings** : parmi les candidats, AsyncAPI pour la description des contrats d'événements (C1.2) et B2MML pour le vocabulaire (C2.6).
- **Gouvernance** : voir [GOVERNANCE.md](../../GOVERNANCE.md).

## 15. Références

Voir la [section 15 de la version anglaise](../../SPEC.md#15-references).

## 16. Attribution

© 2026 Sean Lamet et les contributeurs KORS. Ce document est sous licence [Creative Commons Attribution 4.0 International](../../LICENSE). Pour le réutiliser, créditer :

> KORS, Kernel for Operations and Resources System. Sean Lamet / Dekrow, 2026. https://github.com/dekrow-corp/kors, CC BY 4.0.

Si vous modifiez le texte, indiquez-le, et ne présentez pas le texte modifié comme la spécification KORS.

Les schémas de [schemas/](../../schemas/) ne sont pas couverts par cette licence. Ils sont sous [licence Apache, version 2.0](../../schemas/LICENSE).
