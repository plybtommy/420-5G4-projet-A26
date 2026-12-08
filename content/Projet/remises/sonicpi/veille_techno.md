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
| **Mode**   | agent avec accès web (recherche web)                                          |
| **Date**   | 8 décembre 2026                                                               |

**Prompt initial :**

> Peux-tu me trouver des sources qui peuvent m'aider à faire ma recherche sur Sonic Pi ?

**Résumé de la réponse obtenue :**

Le modèle a fait trois recherches web et a classé les sources trouvées en catégories :

- **Documentation officielle :** le [tutoriel de sonic-pi.net](https://sonic-pi.net/tutorial.html), aussi intégré dans l'application avec la liste des synthés, des échantillons et des effets, ainsi que la page *Getting Started* du [wiki GitHub](https://github.com/sonic-pi-net/sonic-pi/wiki/Getting-Started).
- **Articles scientifiques :**
  - Aaron et Blackwell (2013), *From Sonic Pi to Overtone*, ACM FARM ;
  - Aaron, Blackwell et Burnard (2016), *The development of Sonic Pi and its use in educational partnerships*, Journal of Music, Technology & Education ;
  - Aaron (2016), *Sonic Pi – performance in education, technology and art* ;
  - le chapitre *Learning from Live Coding* (Routledge).
- **Article sur l'enseignement :** [Live Coding Education](https://sonic-pi.net/files/articles/Live-Coding-Education.pdf), de Sam Aaron, qui explique la philosophie du logiciel : ne garder que des fonctions qu'un enfant de dix ans peut comprendre.
- **Livre :** *Code Music with Sonic Pi* (collection MagPi Essentials, fondation Raspberry Pi), écrit par Sam Aaron, gratuit sous licence Creative Commons.
- **Guides et articles :** un guide de l'Université de York et des articles du magazine MagPi sur les techniques de live coding.
- **Mise en garde du modèle :** plusieurs résultats sont des copies non officielles (gists GitHub, Google Docs, PDF sur archive.org ou Scribd). Il conseille de se fier au site officiel et au dépôt GitHub pour la version à jour. Il précise aussi qu'il n'a pas trouvé le texte complet de l'article de 2016 : son contenu n'est donc pas confirmé.

**Discussion :**

La réponse est utile pour démarrer : elle donne des sources variées (documentation, articles scientifiques, livre, guides) et les classe par type. Le modèle signale lui-même les copies non officielles et ce qu'il n'a pas pu vérifier. Par contre, elle est incomplète : elle ne parle pas de la version actuelle (v5) ni de Sonic Pi Web, des sources qu'il a fallu chercher ensuite dans les notes de version GitHub. Plusieurs sources sont anciennes (2013 à 2016), donc elles expliquent bien les fondements du langage, mais pas son état actuel.

---

## 2. Audit des citations

Nous avons ouvert les sources citées par l'IA et comparé chaque affirmation.

| Affirmation de l'IA | Source | Verdict |
|---|---|---|
| L'article *Live Coding Education* explique qu'on ne garde que des fonctions qu'un enfant de dix ans peut comprendre | [PDF de l'article](https://sonic-pi.net/files/articles/Live-Coding-Education.pdf) : « features that may be easily understood by and taught to a ten-year-old child » | ✅ Fidèle, mais c'est un article de magazine de 4 pages (édition pour enseignants de la fondation Raspberry Pi), pas un article scientifique |
| Le livre *Code Music with Sonic Pi* est écrit par Sam Aaron et gratuit sous licence Creative Commons | [Page du livre](https://magazine.raspberrypi.com/books/essentials-sonic-pi-v1) : PDF gratuit, licence CC BY-NC-SA 3.0, février 2016 | ✅ Fidèle |
| Article de 2016 : Aaron, Blackwell et Burnard, *Journal of Music, Technology & Education* | [Crossref, DOI 10.1386/jmte.9.1.75_1](https://doi.org/10.1386/jmte.9.1.75_1) : vol. 9, n° 1, p. 75-94 | ✅ L'article existe ; son contenu n'est pas vérifié (texte complet payant), comme l'IA l'a elle-même signalé |
| « Sonic Pi est disponible pour Windows, macOS et Raspberry Pi OS » (wiki *Getting Started*) | [Wiki GitHub](https://github.com/sonic-pi-net/sonic-pi/wiki/Getting-Started), modifié pour la dernière fois en novembre 2022 | ⚠️ Fidèle à la page, mais la page est dépassée : aujourd'hui, il existe une version Linux (AppImage) et Sonic Pi Web |
| Le guide de l'Université de York présente Sonic Pi comme un outil de création musicale utile pour apprendre la programmation | [Guide de York](https://subjectguides.york.ac.uk/coding/sonic-pi) | ✅ Fidèle |
| Aaron (2016), *Sonic Pi – performance in education, technology and art*, et le chapitre *Learning from Live Coding* (Routledge) | trouvés via Wikipédia et des copies partielles sur academia.edu | ⚠️ Non vérifié : l'IA les cite à partir de sources secondaires, nous n'avons pas pu ouvrir les textes originaux |

**Verdict :**

L'IA résume fidèlement les sources qu'elle a réellement ouvertes : les citations et les détails (licence, auteurs, revue) correspondent. Elle ne vérifie pas si une source est à jour : la page du wiki date de 2022 et donne une liste de plateformes dépassée. Certaines références sont citées à partir de sources secondaires (Wikipédia, copies partielles), qu'il faut retrouver soi-même. Il faut donc ouvrir chaque source et regarder sa date avant de l'utiliser.

---

## 3. Comparaison méthodologique

Nous avons comparé ce que chaque source nous apprend sur l'état actuel de Sonic Pi.

| Source                                                                                                          | Connaît la v5 ? | Connaît la version web ? | Remarque                                                         |
| --------------------------------------------------------------------------------------------------------------- | --------------- | ------------------------ | ---------------------------------------------------------------- |
| IA sans recherche                                                                                               | ❌              | ❌                       | connaissances d'entraînement datées                              |
| IA avec recherche web (prompt de la section 1)                                                                  | ❌              | ❌                       | sources variées et bien classées, mais surtout anciennes (2013-2016) |
| [Wikipédia anglais](https://en.wikipedia.org/wiki/Sonic_Pi)                                                     | ❌              | ❌                       | article très court                                               |
| [Wikipédia français](https://fr.wikipedia.org/wiki/Sonic_Pi)                                                    | ❌              | ❌                       | dépassé : mentionne encore SuperCollider et JACK comme prérequis |
| [Wikidata](https://www.wikidata.org/wiki/Q21592138)                                                             | ✅ (5.0.0)      | ❌                       | à jour sur les numéros de version seulement                      |
| Sources officielles ([GitHub](https://github.com/sonic-pi-net/sonic-pi), [sonic-pi.net](https://sonic-pi.net/)) | ✅              | ✅                       | les plus fiables et à jour, mais dispersées et en anglais        |

**Verdict :**

Les sources officielles sont les plus exactes et les plus récentes. L'IA avec accès web est rapide pour trouver des sources variées (articles, livre, guides), mais elle ne donne pas l'état actuel de la technologie si on ne le lui demande pas précisément. Wikipédia, surtout en français, est en retard sur la technologie. Pour un sujet qui évolue vite, il faut remonter aux notes de version officielles.

---

## 4. Source pivot

**Source pivot retenue :** le site officiel [sonic-pi.net](https://sonic-pi.net/) et son **tutoriel intégré** (disponible dans l'application et en ligne, traduit en français).

**Justification :**

- écrite par l'auteur du logiciel (Sam Aaron) ;
- toujours à jour avec la version actuelle (v5), contrairement à Wikipédia ;
- pensée pour l'enseignement : elle couvre les synthés, les effets, les boucles `live_loop` et la gestion du temps ;
- gratuite et accessible en français.

Les [notes de version GitHub](https://github.com/sonic-pi-net/sonic-pi/releases) la complètent pour l'historique et les nouveautés.

---

## 5. Corpus pour les notes de cours

| Source                                                                                                                                                                                                                          | Type                          | Raison du choix                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------------------------------------------------- |
| [sonic-pi.net](https://sonic-pi.net/) et son tutoriel                                                                                                                                                                           | documentation officielle      | source pivot, à jour, en français                                       |
| [Dépôt GitHub et notes de version](https://github.com/sonic-pi-net/sonic-pi/releases)                                                                                                                                           | dépôt et changelog            | historique exact des versions, preuve de l'activité du projet           |
| Aaron, S., Orchard, D. et Blackwell, A. F. (2014). _Temporal semantics for a live coding language_. ACM FARM. [DOI 10.1145/2633638.2633648](https://doi.org/10.1145/2633638.2633648)                                            | article scientifique          | théorie de la gestion du temps (`sleep`), l'aspect le plus informatique |
| [Démo SuperSonic](https://sonic-pi.net/supersonic/demo.html)                                                                                                                                                                    | documentation technique       | le nouveau moteur audio (WebAssembly, AudioWorklet)                     |

**Sources écartées :** Wikipédia (en retard, voir la section 3) et les blogues qui reprennent l'ancienne documentation.

---

## 6. Communauté et réseaux sociaux

| Source                                                               | Ce qu'elle apporte                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [Forum in_thread](https://in-thread.sonic-pi.net/)                   | forum officiel, actif (nouveaux sujets chaque semaine, entraide pour débutants) |
| Vidéos YouTube liées depuis [sonic-pi.net](https://sonic-pi.net/)    | performances et présentations de Sam Aaron                                      |
| [Issues et commits GitHub](https://github.com/sonic-pi-net/sonic-pi) | santé technique du projet                                                       |

**État de la communauté :**

La communauté est petite, mais active et stable : le projet existe depuis 2013 et une version majeure (v5) est sortie en 2026. Elle n'est pas portée par une entreprise ni par la publicité. Limite à noter : le projet repose en grande partie sur une seule personne, Sam Aaron, auteur de la grande majorité des commits, ce qui représente un risque pour son avenir.
