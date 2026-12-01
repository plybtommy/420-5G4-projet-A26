+++
title = "Veille technologique"
weight = 1
+++

## Plan de recherche

**Sujet ciblé :** Sonic Pi, un environnement de live coding musical, et son évolution récente.

**Questions de recherche :**

- Qu'est-ce que Sonic Pi et à quoi sert-il (enseignement, performance) ?
- Où en est la technologie aujourd'hui (version actuelle, nouveautés) ?
- Le projet est-il vivant (activité du dépôt, communauté) ?
- Quelles sources sont fiables pour construire un cours et un atelier ?

---

## 1. Premiers prompts et réponse d'un LLM

|            |                                                                               |
| ---------- | ----------------------------------------------------------------------------- |
| **Outil**  | Claude Code (application de bureau)                                           |
| **Modèle** | Claude Opus 5.5 (`claude-opus-5-5`)                                           |
| **Mode**   | agent avec accès web (lecture de pages officielles, API GitHub, API Crossref) |
| **Date**   | 1er décembre 2026                                                             |

**Prompt initial :**

> voici mon depot du site que tu dois ajouter le nouveau "cours" sur sonic pi. On commence par la veille technologique. Explique moi en gros c'est quoi la veille technologique et fait des recherches

**Résumé de la réponse obtenue :**

- **Version actuelle :** Sonic Pi **v5.0.0 « SuperSonic »**, publiée le 7 août 2026. Le moteur audio _scsynth_ de SuperCollider est remplacé par _SuperSonic_, un portage de scsynth qui permet de changer de carte son sans redémarrer.
- **Nouveautés v5 :** `link_audio` (Ableton Link), `use_bpm :midi`, manettes de jeu, enregistrement vidéo, nouvelle interface (Quickstart Cards, documentation interactive), accessibilité.
- **Changements incompatibles :** `set_volume!` passe d'une échelle de 0-5 à 0-1, nouvelle fonction `set_drive!`.
- **Trois versions disponibles :** application (Windows, macOS, Linux, gratuite), **Sonic Pi Web dans le navigateur (gratuite)**, plugin VST3/AU (payant, 59 $).
- **Santé du projet :** environ 12 300 étoiles et 1 000 forks sur GitHub, commits quotidiens (décembre 2026), plus de 200 contributeurs, projet créé à l'Université de Cambridge avec la fondation Raspberry Pi.
- **Sources scientifiques :** deux articles de Sam Aaron (ACM FARM 2013 et 2014).

**Discussion :**

<!-- À reformuler : la réponse est-elle complète ? qu'est-ce qui manque ? -->

La réponse donne une bonne vue d'ensemble de l'état actuel de Sonic Pi, avec des dates et des numéros de version précis. Point important : **avant** d'effectuer ses recherches, le modèle avait affirmé que Sonic Pi devait être installé et recommandait un autre outil (Strudel) pour un atelier en classe. Cette information était dépassée : une version web gratuite existe. Une IA sans accès web répond avec des connaissances d'entraînement qui peuvent être en retard sur la technologie.

---

## 2. Audit des citations

J'ai ouvert les sources citées par l'IA et comparé chaque affirmation.

| Affirmation de l'IA                                                   | Source                                                                                              | Verdict                                                   |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| v5.0.0 « SuperSonic » publiée le 7 août 2026, scsynth remplacé        | [Notes de version GitHub](https://github.com/sonic-pi-net/sonic-pi/releases)                        | ✅ Fidèle                                                 |
| Changements incompatibles (`set_volume!`, `set_drive!`)               | [Notes de version v5.0.0](https://github.com/sonic-pi-net/sonic-pi/releases)                        | ✅ Fidèle                                                 |
| v4.6 « Tuplet » (juin 2025), fonction `tuplets`                       | [Notes de version v4.6.0](https://github.com/sonic-pi-net/sonic-pi/releases)                        | ✅ Fidèle                                                 |
| « Conçu pour enseigner la musique et l'informatique en classe »       | [TOPLAP – About](https://toplap.org/about/)                                                         | ✅ Fidèle                                                 |
| Origine : Université de Cambridge et fondation Raspberry Pi           | [sonic-pi.net](https://sonic-pi.net/)                                                               | ✅ Fidèle                                                 |
| « Le site annonce Sonic Pi v5.1 »                                     | [sonic-pi.net](https://sonic-pi.net/) affiche « v5.1 Web », la dernière version GitHub est la 5.0.0 | ⚠️ Extrapolation : la 5.1 concerne la version web         |
| « SuperSonic = scsynth compilé en WebAssembly »                       | [Démo SuperSonic](https://sonic-pi.net/supersonic/demo.html)                                        | ⚠️ Vrai pour la version web, à nuancer pour l'application |
| « Strudel a déménagé de GitHub vers Codeberg »                        | dépôt GitHub inactif depuis juin 2025, [dépôt Codeberg](https://codeberg.org/uzu/strudel) actif     | ⚠️ Déduction, pas d'annonce officielle consultée          |
| « Sonic Pi doit être installé » (réponse donnée avant les recherches) | [sonic-pi.net](https://sonic-pi.net/) : version web gratuite                                        | ❌ Faux, information dépassée                             |

**Verdict :**

<!-- À reformuler -->

Quand l'IA cite une source qu'elle vient de consulter, elle est fidèle pour les faits précis (dates, versions, fonctions). Elle extrapole cependant lorsqu'elle relie plusieurs informations entre elles. Sans recherche, elle a donné une information dépassée avec la même assurance. Il faut donc exiger les sources et vérifier les liens entre les faits.

---

## 3. Comparaison méthodologique

J'ai comparé la même question (« où en est Sonic Pi ? ») sur plusieurs sources.

| Source                                                                                                          | Connaît la v5 ? | Connaît la version web ? | Remarque                                                         |
| --------------------------------------------------------------------------------------------------------------- | --------------- | ------------------------ | ---------------------------------------------------------------- |
| IA sans recherche                                                                                               | ❌              | ❌                       | connaissances d'entraînement datées                              |
| IA avec recherche web                                                                                           | ✅              | ✅                       | rapide et complète, mais quelques extrapolations                 |
| [Wikipédia anglais](https://en.wikipedia.org/wiki/Sonic_Pi)                                                     | ❌              | ❌                       | article très court                                               |
| [Wikipédia français](https://fr.wikipedia.org/wiki/Sonic_Pi)                                                    | ❌              | ❌                       | dépassé : mentionne encore SuperCollider et JACK comme prérequis |
| [Wikidata](https://www.wikidata.org/wiki/Q21592138)                                                             | ✅ (5.0.0)      | ❌                       | à jour sur les numéros de version seulement                      |
| Sources officielles ([GitHub](https://github.com/sonic-pi-net/sonic-pi), [sonic-pi.net](https://sonic-pi.net/)) | ✅              | ✅                       | les plus fiables et à jour, mais dispersées et en anglais        |

**Verdict :**

<!-- À reformuler -->

Les sources officielles sont les plus exactes et les plus récentes. L'IA avec accès web est la plus rapide pour cartographier le sujet, à condition de vérifier ses affirmations. Wikipédia, surtout en français, est en retard sur la technologie. Pour un sujet qui évolue vite, il faut remonter aux notes de version officielles.

---

## 4. Source pivot
 
**Source pivot retenue :** le site officiel [sonic-pi.net](https://sonic-pi.net/) et son **tutoriel intégré** (disponible dans l'application et en ligne, traduit en français).
 
**Justification :**
 
<!-- À reformuler -->
 
- écrite par l'auteur du logiciel (Sam Aaron) ;
- toujours à jour avec la version actuelle (v5), contrairement à Wikipédia ;
- pensée pour l'enseignement : elle couvre les synthés, les effets, les boucles `live_loop` et la gestion du temps ;
- gratuite et accessible en français.
 
Les [notes de version GitHub](https://github.com/sonic-pi-net/sonic-pi/releases) la complètent pour l'historique et les nouveautés.
 
---
 
## 5. Corpus pour les notes de cours
 
| Source | Type | Raison du choix |
|---|---|---|
| [sonic-pi.net](https://sonic-pi.net/) et son tutoriel | documentation officielle | source pivot, à jour, en français |
| [Dépôt GitHub et notes de version](https://github.com/sonic-pi-net/sonic-pi/releases) | dépôt et changelog | historique exact des versions, preuve de l'activité du projet |
| Aaron, S. et Blackwell, A. F. (2013). *From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages*. ACM FARM. [DOI 10.1145/2505341.2505346](https://doi.org/10.1145/2505341.2505346) | article scientifique | fondements et objectifs pédagogiques du langage |
| Aaron, S., Orchard, D. et Blackwell, A. F. (2014). *Temporal semantics for a live coding language*. ACM FARM. [DOI 10.1145/2633638.2633648](https://doi.org/10.1145/2633638.2633648) | article scientifique | théorie de la gestion du temps (`sleep`), l'aspect le plus informatique |
| [Démo SuperSonic](https://sonic-pi.net/supersonic/demo.html) | documentation technique | le nouveau moteur audio (WebAssembly, AudioWorklet) |
| [TOPLAP](https://toplap.org/about/) | organisation de la communauté | contexte du live coding et des Algoraves |
 
**Sources écartées :** Wikipédia (en retard, voir la section 3) et les blogues qui reprennent l'ancienne documentation.
 
---
 
## 6. Communauté et réseaux sociaux
 
| Source | Ce qu'elle apporte |
|---|---|
| [Forum in_thread](https://in-thread.sonic-pi.net/) | forum officiel, actif (nouveaux sujets chaque semaine, entraide pour débutants) |
| [TOPLAP](https://toplap.org/) (forum, Discord, Mastodon) | communauté du live coding au sens large, événements et nouveaux outils |
| Vidéos YouTube liées depuis [sonic-pi.net](https://sonic-pi.net/) | performances et présentations de Sam Aaron |
| [Issues et commits GitHub](https://github.com/sonic-pi-net/sonic-pi) | santé technique du projet |
 
**État de la communauté :**
 
<!-- À reformuler -->
 
La communauté est petite, mais active et stable : le projet existe depuis 2013 et une version majeure (v5) est sortie en 2026. Elle n'est pas portée par une entreprise ni par la publicité. Limite à noter : le projet repose en grande partie sur une seule personne, Sam Aaron, auteur de la grande majorité des commits, ce qui représente un risque pour son avenir.
