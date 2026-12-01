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

## 3. Architecture

Derrière son interface simple, Sonic Pi est un système composé de plusieurs programmes qui communiquent entre eux. Comprendre cette architecture explique pourquoi la musique ne s'arrête pas quand on modifie le code, et pourquoi le timing reste précis.

### Les trois composants de l'application

```
┌───────────────────────┐   messages OSC   ┌────────────────────────┐   messages OSC   ┌────────────────────┐
│  Interface (GUI)      │ ───────────────► │  Serveur du langage    │ ───────────────► │  Moteur audio      │
│  C++ / Qt             │   (code à jouer) │  Ruby                  │   (quel synthé,  │  SuperSonic        │
│  éditeur, aide, logs  │ ◄─────────────── │  exécute le code,      │    quand, avec   │  (ex-scsynth)      │
│                       │   (erreurs, logs)│  planifie les sons     │    quels params) │  produit le son    │
└───────────────────────┘                  └────────────────────────┘                  └────────────────────┘
```

1. **L'interface graphique** est écrite en **C++** avec la bibliothèque **Qt**. Elle contient l'éditeur de code (basé sur QScintilla), l'aide intégrée, le journal et les visualisations. Elle ne produit aucun son : quand on clique sur *Run*, elle envoie simplement le code au serveur.
2. **Le serveur du langage** est écrit en **Ruby**. C'est lui qui exécute le code de l'utilisateur, gère les boucles et les threads, et calcule **à quel moment** chaque son doit être joué.
3. **Le moteur audio** génère réellement le son. Pendant plus de dix ans, Sonic Pi a utilisé **scsynth**, le moteur de synthèse du projet SuperCollider, très puissant mais conçu pour la recherche en audio plutôt que pour des débutants. Depuis la version 5 (2026), il est remplacé par **SuperSonic**, un portage de scsynth écrit par Sam Aaron, qui permet par exemple de changer de carte son sans redémarrer ni couper la musique.

Ce découpage a un avantage majeur : une erreur dans le code n'arrête que la partie du programme concernée (par exemple une seule boucle). Les autres parties continuent de jouer, ce qui permet de corriger l'erreur et de relancer le code sans interrompre la musique, un point essentiel en concert.

### Le protocole OSC

Les composants communiquent avec **OSC** (*Open Sound Control*), un protocole réseau léger très utilisé dans le monde musical, généralement transporté par **UDP**. Un message OSC contient une adresse et des paramètres, par exemple « joue tel synthé, à telle note, avec tel volume ». Les messages peuvent aussi porter un **horodatage** : le serveur peut ainsi envoyer un son *un peu à l'avance* (0,5 seconde par défaut, réglable avec `use_sched_ahead_time`), avec l'instant exact où il doit être joué. Ce mécanisme est au cœur de la précision du timing, présentée à la section 6.

Comme OSC est un protocole ouvert, Sonic Pi peut aussi recevoir et envoyer des messages OSC vers d'autres logiciels ou appareils.

### Sonic Pi Web : tout dans le navigateur

La version web, apparue avec la version 5, reprend la même logique sans aucun serveur :

- le langage est exécuté par **mruby** (une version légère de Ruby) **compilé en WebAssembly** ;
- le son est produit par **SuperSonic**, qui tourne dans le navigateur comme un **AudioWorklet**, c'est-à-dire un fil d'exécution audio à haute priorité ;
- le site est composé uniquement de fichiers statiques, que n'importe quel hébergeur peut servir.

### Garantir le même résultat partout

Comment s'assurer qu'un programme sonne pareil dans l'application et dans le navigateur ? L'équipe utilise le serveur Ruby comme **oracle** : plus de 500 petits programmes de test sont exécutés par le serveur, et les messages OSC qu'il envoie au moteur sont enregistrés. Une autre version du langage passe le test si elle envoie exactement les mêmes messages, au même moment. Si deux versions envoient les mêmes messages OSC, elles produisent le même son. L'équipe prévoit d'ailleurs de remplacer, à terme, le serveur Ruby de l'application par ce nouveau moteur d'exécution.

---

## 4. Les notions de musique minimales

Pas besoin d'être musicien pour utiliser Sonic Pi. Il suffit de connaître quelques notions, que le langage représente de façon très simple.

### Les notes sont des nombres

Chaque note correspond à un **nombre** : plus il est petit, plus le son est grave, et plus il est grand, plus il est aigu, comme les touches d'un piano de gauche à droite. Le nombre **60** correspond au **do** de la 4e octave (le do du milieu du piano).

- ajouter **1** fait monter d'un **demi-ton**, c'est-à-dire la touche suivante du piano (61 est la touche noire de do dièse, 62 est ré) ;
- ajouter **12** fait monter d'une **octave** : la même note, plus aiguë.

On peut aussi écrire les notes avec leur **nom** (notation anglaise : C = do, D = ré, E = mi, etc.), précédé de deux-points, avec le numéro d'octave. Un `s` ajoute un dièse, un `b` un bémol, et `:r` représente un silence.

```ruby
play 60      # do de la 4e octave
play :c4     # la même note, écrite par son nom
play :fs3    # fa dièse de la 3e octave
play :eb3    # mi bémol de la 3e octave
```

### Le temps se compte en battements

Le rythme se construit avec `sleep`, qui attend un certain nombre de **battements** (*beats*). Par défaut, le tempo est de 60 battements par minute : `sleep 1` attend donc une seconde. La commande `use_bpm` change le **tempo** (en *beats per minute*), et toutes les durées s'adaptent automatiquement.

```ruby
use_bpm 120   # deux fois plus rapide : un battement dure 0,5 seconde
play :c4
sleep 1       # attend un battement
play :e4
```

Cette idée est importante : on n'écrit pas des secondes, mais des battements. Changer le tempo d'un morceau ne demande donc de modifier qu'une seule ligne.

### Accords et gammes

Plusieurs `play` écrits sans `sleep` entre eux sonnent **en même temps** : c'est un **accord**. Sonic Pi fournit la fonction `chord`, qui retourne la liste des notes d'un accord à partir de sa note de base et de son type.

Une **gamme** est un ensemble de notes qui sonnent bien ensemble. La fonction `scale` retourne les notes d'une gamme : majeure, mineure, pentatonique, et beaucoup d'autres.

```ruby
play chord(:e3, :minor)                          # accord de mi mineur
sleep 1
play_pattern_timed scale(:c3, :major), 0.25      # gamme de do majeur, note par note
```

Les gammes sont très utiles en programmation musicale : choisir une note **au hasard** dans une gamme donne presque toujours un résultat agréable, alors qu'un nombre complètement aléatoire sonne souvent faux.

---

## Sources
 
- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- TOPLAP, *About* : https://toplap.org/about/
- Notes de version de Sonic Pi (GitHub) : https://github.com/sonic-pi-net/sonic-pi/releases
- Algorave, *About* : https://algorave.com/about/
- Code source de Sonic Pi, notamment `BUILD-WEB.md` et `app/web/README.md` : https://github.com/sonic-pi-net/sonic-pi
- SuperSonic, démonstration et présentation : https://sonic-pi.net/supersonic/demo.html
- Aaron, S. et Blackwell, A. F. (2013). *From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages*. ACM FARM. https://doi.org/10.1145/2505341.2505346
 