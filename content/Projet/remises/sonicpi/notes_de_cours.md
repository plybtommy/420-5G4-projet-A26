+++
title = "Notes de cours"
weight = 2
+++

## 1. Introduction

### Le live coding

Le **live coding** (programmation en direct) consiste à écrire et modifier un programme **pendant qu'il s'exécute**, devant un public. Le code est souvent projeté sur un écran : les spectateurs voient le programme changer en même temps qu'ils entendent la musique (ou voient les images) évoluer. Au lieu d'écrire un programme, de le compiler puis de l'exécuter, le musicien modifie une ligne, la relance, et le résultat change immédiatement, sans arrêter la musique.

Cette pratique est apparue au début des années 2000. Elle est portée par la communauté **TOPLAP**, fondée en 2004, et se retrouve aujourd'hui dans des salles de concert comme dans des soirées appelées **Algoraves** (contraction d'*algorithme* et de *rave*).

### Sonic Pi

**Sonic Pi** est un environnement de live coding musical, gratuit et open source. Son créateur, Sam Aaron, le résume ainsi : c'est un **instrument dont on joue en écrivant du code**.

Il a été conçu au départ comme un **outil d'introduction à l'informatique** pour les écoles, puis il est devenu un véritable instrument de musique, utilisé autant en classe qu'en concert. Cette double nature en fait un bon sujet pour des informaticiens : derrière chaque son se cachent des notions bien connues, comme les boucles, les fonctions, les structures de données, les threads et la synchronisation.

Voici le plus petit programme Sonic Pi : il joue une note, attend une seconde, puis en joue une autre.

```ruby
play 60
sleep 1
play 64
```

Sonic Pi est disponible gratuitement sur Windows, macOS et Linux, ainsi que directement dans un navigateur web avec **Sonic Pi Web**, sans aucune installation.

### Ce que couvrent ces notes

Ces notes présentent l'histoire et l'architecture de Sonic Pi, les quelques notions de musique nécessaires pour coder, le langage, puis sa notion la plus importante : la **gestion du temps et de la concurrence**. Elles se terminent par les cas d'utilisation, une comparaison avec d'autres outils et les limites de la technologie.

---

## Sources

- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- TOPLAP, *About* : https://toplap.org/about/

## 2. Historique et contexte
 
### Une origine universitaire et éducative
 
Sonic Pi est développé depuis **2012** par Sam Aaron, alors chercheur au laboratoire d'informatique de l'**Université de Cambridge**, en collaboration avec la **fondation Raspberry Pi**, l'organisme derrière le Raspberry Pi, un petit ordinateur à bas prix conçu pour l'éducation. Le but était d'offrir aux élèves un moyen ludique d'apprendre la programmation.
 
L'idée de départ est simple : un élève qui entend immédiatement le résultat de son code reste motivé, et apprend sans s'en rendre compte les bases de la programmation. La recherche et le développement ont notamment été soutenus par la fondation britannique **Nesta**, dans le cadre du projet *Sonic Pi: Live & Coding*.
 
Aujourd'hui, Sonic Pi est **indépendant** et **open source** : il est financé principalement par les dons de ses utilisateurs, et plus de 200 personnes ont contribué à son code.
 
### Les grandes versions
 
| Version | Date | Nouveauté marquante |
|---|---|---|
| Débuts | 2012 | projet de recherche à Cambridge |
| v2.0 | février 2015 | première version publiée sur GitHub |
| v4.0 « Link » | juillet 2022 | métronome global : changer le tempo en direct et synchroniser plusieurs ordinateurs (technologie Ableton Link), pour transformer une classe en orchestre |
| v5.0 « SuperSonic » | août 2026 | nouveau moteur audio, version web dans le navigateur |
 
### De la salle de classe à la scène
 
Sonic Pi s'est rapidement retrouvé hors des écoles. Il a été utilisé :
 
- au **Royal Albert Hall** de Londres, où un quatuor Sonic Pi accompagnait 1 000 jeunes musiciens ;
- dans des ateliers de programmation créative pour près de 2 000 enfants dans 10 pays d'Afrique (*Codebus Africa*) ;
- en concert, notamment au festival **Moogfest 2016**, salué par le magazine *Rolling Stone* ;
- jusqu'à bord de la **Station spatiale internationale**, dans le cadre du programme éducatif Astro Pi.
 
### La communauté du live coding
 
Sonic Pi fait partie d'un mouvement plus large. La communauté **TOPLAP** promeut le live coding depuis 2004, et les **Algoraves** sont des soirées où des musiciens créent de la musique électronique en direct à partir d'algorithmes. On y croise Sonic Pi aux côtés d'autres outils comme TidalCycles, SuperCollider ou Gibber. L'esprit de cette communauté est l'ouverture : presque tous ces logiciels sont gratuits, modifiables et partagés librement.
 
---
 
## Sources
 
- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- TOPLAP, *About* : https://toplap.org/about/
- Notes de version de Sonic Pi (GitHub) : https://github.com/sonic-pi-net/sonic-pi/releases
- Algorave, *About* : https://algorave.com/about/
- Aaron, S. et Blackwell, A. F. (2013). *From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages*. ACM FARM. https://doi.org/10.1145/2505341.2505346
 