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
