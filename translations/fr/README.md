# KORS

> Traduction française, non normative. Le texte de référence est la [version anglaise](../../README.md) ; en cas d'écart, elle prévaut.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24351682.svg)](https://doi.org/10.5281/zenodo.24351682)

**Kernel for Operations and Resources System.** Un concept d'architecture pour les logiciels de production. Pas une technologie, pas un produit.

L'UNS répond à "comment je rassemble mes données". i3X répond à "comment une application lit ces données de la même façon sur toutes les plateformes". KORS répond à "comment je construis des outils de production qui n'ont jamais besoin d'être intégrés entre eux".

Le réflexe habituel dans une usine est d'acheter les logiciels un par un, puis de payer quelqu'un pour les faire se parler. Ça marche, plus ou moins, jusqu'à la prochaine mise à jour. KORS prend le problème dans l'autre sens : au lieu de relier les applications après coup, les services sont construits dès le départ sur un vocabulaire partagé et des événements partagés.

## Les cinq critères

Un système peut se dire KORS s'il coche les cinq. Pas quatre sur cinq.

1. **Communication par événements** : chaque changement d'état métier est publié par le service qui en est propriétaire, selon un contrat versionné.
2. **Vocabulaire commun aux frontières** : les échanges utilisent un vocabulaire commun dérivé d'ISA-95 ; chaque service reste libre de son modèle interne.
3. **Autonomie de chaque service** : chacun se déploie, évolue et tombe en panne seul.
4. **Modularité d'adoption** : chaque service vaut quelque chose seul, et plus avec les autres.
5. **Données ouvertes** : contrats documentés, export complet, hébergement au choix du client.

La définition complète, la liste de contrôle et les exemples sont dans la [spécification](SPEC.md).

## Bindings

Certaines exigences peuvent être satisfaites avec un standard qui existe déjà. Un binding dit comment. La version 0.2 en définit deux :

- **CloudEvents** pour les champs que tout événement doit porter (C1.6).
- **i3X** pour l'API d'accès (C5.3).

Aucun binding n'est requis. Un système qui en revendique un en satisfait toutes les règles. KORS et i3X sont complémentaires : KORS contraint la façon dont les applications de production sont construites, i3X standardise la façon dont leurs données se lisent. Un KORS peut exposer i3X ; i3X seul ne fait pas un KORS.

## Ce que KORS n'est pas

- **Une technologie.** NATS, Kafka, MQTT ou Dapr peuvent servir à en construire un. Ils sont interchangeables.
- **Un middleware.** KORS décrit comment des services sont construits pour se parler, pas comment relier après coup des logiciels existants.
- **Une marque.** N'importe qui peut construire un KORS et le dire, à condition de cocher les cinq critères.

## Dans ce dépôt

Seuls ce fichier et la spécification sont traduits. Les autres fichiers sont en anglais.

| Fichier | Contenu |
|---|---|
| [SPEC.md](SPEC.md) | La spécification : définitions, les cinq critères, conformité, bindings, liste de contrôle, travaux voisins (traduction ; [texte normatif](../../SPEC.md)) |
| [CONFORMANCE.md](../../CONFORMANCE.md) | Comment déclarer qu'un système est KORS, avec un modèle de déclaration |
| [schemas/](../../schemas/) | Schéma JSON Schema du manifeste de conformité, avec un exemple (Apache-2.0) |
| [CHANGELOG.md](../../CHANGELOG.md) | Chaque changement de la spécification, version par version |
| [GOVERNANCE.md](../../GOVERNANCE.md) | Qui maintient la spécification, comment elle évolue, comment le nom s'utilise |
| [CONTRIBUTING.md](../../CONTRIBUTING.md) | Comment proposer un changement |
| [AUTHORS.md](../../AUTHORS.md) | Auteurs et contributeurs |
| [CITATION.cff](../../CITATION.cff) | Métadonnées de citation |
| [translations/](../) | Traductions non normatives (français) |

## Origine

KORS a été conçu et nommé par Sean Lamet en 2026. Ce dépôt en est la première publication et la référence : la version 0.1 a été publiée le 18 novembre 2026. La version courante est la 0.2, publiée le 30 novembre 2026.

Il est publié par [Dekrow](https://dekrow.com) ([dekrow-corp](https://github.com/dekrow-corp) sur GitHub), qui en est le premier utilisateur, pas le propriétaire.

KORS ne prétend pas avoir inventé ses briques. Les événements, un vocabulaire ISA-95 partagé, des services autonomes, la modularité d'adoption et les données ouvertes ont chacun une histoire, reconnue dans la [section 12 de la spécification](SPEC.md#12-travaux-voisins-et-ce-que-kors-leur-doit). Ce qui naît ici, c'est le nom, la définition de KORS comme réunion de ces cinq propriétés au niveau des applications de production, et les critères qui la rendent vérifiable.

## Licence et citation

Les textes de ce dépôt sont © 2026 Sean Lamet et les contributeurs KORS, sous licence [Creative Commons Attribution 4.0 International](../../LICENSE) (CC BY 4.0). Vous pouvez les copier, les traduire et les adapter, y compris à des fins commerciales, à condition de créditer l'origine, de renvoyer à la licence et de signaler vos modifications :

> KORS, Kernel for Operations and Resources System. Sean Lamet / Dekrow, 2026. https://github.com/dekrow-corp/kors, CC BY 4.0.

Les schémas de [schemas/](../../schemas/) font exception. Ils sont faits pour être embarqués dans des outils, ils sont donc sous [licence Apache, version 2.0](../../schemas/LICENSE). En résumé : les textes sont sous CC BY 4.0, les schémas sous Apache-2.0.

Chaque version est archivée sur Zenodo avec un DOI :

- Toutes versions : [10.5281/zenodo.24351682](https://doi.org/10.5281/zenodo.24351682)
- Version 0.2 : [10.5281/zenodo.24685524](https://doi.org/10.5281/zenodo.24685524)
- Version 0.1 : [10.5281/zenodo.24351683](https://doi.org/10.5281/zenodo.24351683)

Pour citer une version précise, utilisez son DOI ou [CITATION.cff](../../CITATION.cff).

Ce que couvre la licence : le texte. Les idées décrites ici sont libres d'être mises en œuvre par quiconque, sans permission, redevance ni notification.

## Utiliser le nom

KORS n'est pas une marque déposée et n'a pas vocation à le devenir. Deux demandes, dans l'intérêt de tous ceux qui s'appuient sur ce mot :

- Ne dites qu'un système est KORS que s'il satisfait les cinq critères, et dites de quelle version de la spécification vous parlez. Voir [CONFORMANCE.md](../../CONFORMANCE.md).
- Ne présentez pas une version modifiée de ces textes comme la spécification KORS, et ne laissez pas entendre que les auteurs l'approuvent.

## Contribuer

Voir [CONTRIBUTING.md](../../CONTRIBUTING.md), [GOVERNANCE.md](../../GOVERNANCE.md) et le [code de conduite](../../CODE_OF_CONDUCT.md).

## Contact

Les questions sur la spécification passent par les [issues](https://github.com/dekrow-corp/kors/issues). Pour tout le reste : contact@dekrow.com.
