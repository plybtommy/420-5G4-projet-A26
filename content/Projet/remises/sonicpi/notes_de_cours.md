+++
title = "Notes de cours"
weight = 2
+++

## 1. Introduction

Le **live coding** (programmation en direct) consiste à écrire et modifier un programme **pendant qu'il s'exécute**, devant un public. Le code est projeté sur un écran : on voit le programme changer en même temps qu'on entend la musique évoluer. Cette pratique est portée depuis 2004 par la communauté **TOPLAP**, et on la retrouve dans des soirées appelées **Algoraves** (*algorithme* + *rave*).

**Sonic Pi** est un environnement de live coding musical, gratuit et open source. Son créateur, Sam Aaron, le décrit comme un **instrument dont on joue en écrivant du code**. Conçu au départ pour enseigner l'informatique dans les écoles, il est aussi utilisé en concert. On y retrouve des notions bien connues des informaticiens, comme les boucles et les fonctions.

Voici le plus petit programme Sonic Pi : il joue une note, attend une seconde, puis en joue une autre.

```ruby
play 60
sleep 1
play 64
```

Sonic Pi fonctionne sur Windows, macOS et Linux, et directement dans un navigateur avec **Sonic Pi Web**, sans installation.

Ces notes présentent l'histoire et le fonctionnement de Sonic Pi, les notions de musique nécessaires, le langage de base, puis comment faire jouer plusieurs boucles en même temps. Elles se terminent par les cas d'utilisation, une comparaison avec d'autres outils et les limites de la technologie.

---

## 2. Historique et contexte

Sonic Pi est développé depuis **2012** par Sam Aaron, alors chercheur à l'**Université de Cambridge**, en collaboration avec la **fondation Raspberry Pi**. Le but : qu'un élève qui entend immédiatement le résultat de son code reste motivé et apprenne la programmation en s'amusant. Aujourd'hui, le projet est **indépendant**, financé par des dons, et plus de 200 personnes ont contribué à son code.

| Version | Date | Nouveauté marquante |
|---|---|---|
| Débuts | 2012 | projet de recherche à Cambridge |
| v2.0 | février 2015 | première version publiée sur GitHub |
| v4.0 « Link » | juillet 2022 | métronome global : synchroniser plusieurs ordinateurs (Ableton Link) |
| v5.0 « SuperSonic » | août 2026 | nouveau moteur audio, version web dans le navigateur |

Sonic Pi est vite sorti des écoles : concert au **Royal Albert Hall**, ateliers pour 2 000 enfants dans 10 pays d'Afrique (*Codebus Africa*), festival **Moogfest 2016**, et même à bord de la **Station spatiale internationale** (programme Astro Pi).

Sonic Pi fait partie d'un mouvement plus large : dans les Algoraves, on le croise aux côtés d'autres outils comme TidalCycles, SuperCollider ou Gibber. L'esprit de cette communauté est l'ouverture : presque tous ces logiciels sont gratuits, modifiables et partagés librement.

---

## 3. Comment ça fonctionne

Sonic Pi est composé de trois parties qui communiquent entre elles :

```
┌──────────────────┐         ┌────────────────────┐         ┌──────────────────┐
│  Interface       │ ──────► │ Serveur            │ ──────► │  Moteur audio    │
│  (l'éditeur)     │         │ (exécute le code)  │         │  (fait le son)   │
└──────────────────┘         └────────────────────┘         └──────────────────┘
```

1. **L'interface** est la fenêtre où on écrit le code. Quand on clique sur *Run*, elle envoie le code au serveur.
2. **Le serveur**, écrit en Ruby, exécute le code et calcule **à quel moment** chaque son doit être joué.
3. **Le moteur audio** produit le son. Depuis la version 5, il s'appelle **SuperSonic**.

Les trois parties s'échangent des messages avec **OSC** (*Open Sound Control*), un protocole réseau très utilisé en musique. Le serveur envoie chaque son **un peu à l'avance** (0,5 seconde), avec l'heure exacte où il doit être joué : c'est ce qui rend le rythme précis.

Grâce à ce découpage, une erreur dans le code n'arrête que la partie concernée : le reste de la musique continue de jouer, ce qui est essentiel en concert.

**Sonic Pi Web** fait la même chose directement dans le navigateur, sans rien installer.

---

## 4. Les notions de musique minimales

Pas besoin d'être musicien : quelques notions suffisent.

**Les notes sont des nombres.** 60 correspond au **do** du milieu du piano. Ajouter 1 monte d'un **demi-ton** (la touche suivante), ajouter 12 monte d'une **octave**. On peut aussi écrire le nom de la note en notation anglaise (C = do, D = ré, E = mi…) suivi du numéro d'octave.

```ruby
play 60      # do du milieu du piano
play :c4     # la même note, écrite par son nom
```

**Le temps se compte en battements.** `sleep 1` attend un battement. Le tempo par défaut est de 60 battements par minute, et `use_bpm` le change. Comme on écrit des battements et non des secondes, changer la vitesse d'un morceau ne demande qu'une ligne.

```ruby
use_bpm 120   # deux fois plus vite : sleep 1 dure maintenant 0,5 seconde
play 60
sleep 1
play 64
```

**Accords et gammes.** Plusieurs `play` sans `sleep` entre eux sonnent en même temps : c'est un **accord**. Une **gamme** est un ensemble de notes qui sonnent bien ensemble. Sonic Pi fournit `chord` et `scale` pour ne pas avoir à les écrire à la main.

```ruby
play chord(:e3, :minor)   # les 3 notes de l'accord de mi mineur, en même temps
```

---

## 5. Le langage de base

Le langage de Sonic Pi est basé sur **Ruby**, mais on n'a besoin que de quelques commandes pour commencer.

### Jouer des sons

- `play` joue une note avec un **synthé** (un instrument électronique). `use_synth` choisit le synthé.
- `sample` joue un **échantillon**, un son déjà enregistré (batterie, voix…). Sonic Pi en fournit un grand nombre.

```ruby
use_synth :prophet   # change d'instrument
play 50
sample :bd_haus      # un coup de grosse caisse
```

### Les paramètres

On peut modifier un son en ajoutant des **paramètres** après une virgule :

| Paramètre | Rôle | Exemple |
|---|---|---|
| `amp:` | volume (1 = normal) | `play 60, amp: 0.5` |
| `release:` | durée du son | `play 60, release: 2` |
| `rate:` | vitesse d'un échantillon | `sample :loop_amen, rate: 0.5` |

### Les boucles

`4.times do ... end` répète un bloc 4 fois.

```ruby
4.times do
  sample :bd_haus   # grosse caisse
  sleep 0.5         # attend un demi-battement
end
```

### Le hasard

`choose` choisit un élément au hasard dans une liste. Particularité : ce hasard est **reproductible**. Chaque fois qu'on clique sur *Run*, les mêmes valeurs « au hasard » sortent, donc un morceau sonne pareil sur tous les ordinateurs.

```ruby
4.times do
  play choose([60, 64, 67])   # une note au hasard parmi les trois
  sleep 0.5
end
```

### Les fonctions

`define` crée une fonction, c'est-à-dire un morceau de musique qu'on peut rejouer en l'appelant par son nom.

```ruby
define :refrain do   # crée une fonction appelée refrain
  play 60
  sleep 0.5
  play 64
end

refrain              # joue le refrain
```

---

## 6. Le temps et les boucles en parallèle

### `live_loop` : la boucle du live coding

Une `live_loop` est une boucle qui tourne **à l'infini** et qui porte un **nom**. C'est la commande la plus importante de Sonic Pi : on peut modifier son code pendant qu'elle joue, cliquer de nouveau sur *Run*, et la nouvelle version remplace l'ancienne **au tour suivant**, sans arrêter la musique.

```ruby
live_loop :batterie do
  sample :bd_haus
  sleep 0.5
end
```

Une `live_loop` doit toujours contenir un `sleep`. Sinon, elle essaierait de jouer une infinité de sons au même instant, et Sonic Pi l'arrête avec une erreur.

### Plusieurs boucles en même temps

Chaque `live_loop` tourne **en parallèle** des autres (dans son propre *thread*). On peut donc faire jouer plusieurs instruments en même temps, comme un groupe :

```ruby
live_loop :batterie do
  sample :bd_haus
  sleep 0.5
end

live_loop :basse do
  use_synth :tb303
  play :e1
  sleep 0.25
end
```

Sonic Pi garde le rythme parfaitement, même si l'ordinateur met un peu de temps à calculer : les boucles ne se décalent pas les unes par rapport aux autres. Ce fonctionnement est décrit dans un article de Sam Aaron, Dominic Orchard et Alan Blackwell (2014).

### Démarrer une boucle en même temps qu'une autre : `sync`

Une boucle ajoutée en plein morceau peut commencer au mauvais moment. La commande `sync` la fait **attendre le début du prochain tour** d'une autre boucle :

```ruby
live_loop :melodie do
  sync :batterie   # attend la batterie avant de jouer
  play 72
  sleep 1
end
```

---

## 7. Les effets

Un **effet** transforme le son, comme une pédale de guitare : réverbération (`:reverb`), écho (`:echo`), distorsion (`:distortion`), etc. On l'applique avec un bloc `with_fx` : tous les sons **à l'intérieur** du bloc passent par l'effet.

```ruby
with_fx :reverb do   # tout ce qui est dans le bloc a de la réverbération
  play 60
  sleep 0.5
  sample :elec_plip
end
```

Les effets demandent beaucoup de calcul. Si on utilise un effet avec une boucle, il vaut mieux mettre la boucle **dans** l'effet que l'effet dans la boucle, sinon un nouvel effet est créé à chaque tour.

Sonic Pi permet aussi de modifier un son **pendant qu'il joue**, par exemple pour faire glisser une note vers une autre, avec la commande `control`.

---

## 8. Le live coding en pratique

### Jouer devant un public

Le tutoriel recommande de **montrer son écran** au public : cacher son code serait comme jouer de la guitare en cachant ses doigts. Sonic Pi encourage aussi à former un **groupe** : une personne s'occupe de la batterie, une autre de la basse, etc. La version 5 permet en plus d'**enregistrer une session en vidéo**.

### Jouer avec d'autres appareils

Sonic Pi peut aussi communiquer avec du matériel et d'autres logiciels :

- un **clavier ou un synthé MIDI** (le protocole standard des instruments électroniques), pour jouer des notes ou en recevoir ;
- d'autres logiciels, grâce aux messages **OSC** ;
- un **micro ou une guitare**, dont le son passe dans les effets de Sonic Pi.

### Jouer ensemble : Ableton Link

Depuis la version 4, Sonic Pi utilise **Ableton Link**, une technologie qui partage le même tempo entre plusieurs ordinateurs du même réseau. Une classe entière peut ainsi jouer comme un orchestre, chacun sur son ordinateur, tous en rythme. Link fonctionne aussi avec plus de 200 logiciels et appareils de musique, comme Ableton Live.

---

## 9. Cas d'utilisation

| Usage | Ce que Sonic Pi apporte |
|---|---|
| **Enseignement de la programmation** | Le résultat s'entend immédiatement, ce qui motive les débutants. Le site officiel propose des leçons gratuites, un guide pour les enseignants, et la fondation Raspberry Pi publie des activités pour la classe. |
| **Ateliers et initiation** | Avec Sonic Pi Web, il suffit d'un navigateur : rien à installer sur les postes d'un laboratoire. |
| **Concerts et Algoraves** | Le code projeté devient un instrument, seul ou en groupe synchronisé par Link. |
| **Production musicale** | Le plugin payant (VST3/AU) intègre Sonic Pi dans un logiciel de production musicale (DAW) comme Ableton Live. |
| **Prototypage musical** | Essayer rapidement une idée de rythme ou de mélodie, puis la modifier en direct. |
| **Accessibilité** | L'application est conçue pour être entièrement utilisable au clavier avec un lecteur d'écran (VoiceOver, NVDA, JAWS). |

Pour un cours d'informatique, Sonic Pi est surtout un moyen concret d'enseigner des notions abstraites : une boucle s'entend, et deux boucles en parallèle sont deux instruments qui jouent ensemble.

---

## 10. Comparaison avec d'autres outils

| Outil | Langage | Où il tourne | Approche |
|---|---|---|---|
| **Sonic Pi** | Ruby | application et navigateur | on écrit les étapes une à une : `play`, `sleep`, boucles |
| **TidalCycles** | Haskell | application (utilise SuperCollider pour le son) | on décrit un **motif** répété en une seule ligne |
| **Strudel** | JavaScript | navigateur | version web de TidalCycles |
| **SuperCollider** | sclang | application | plateforme complète de synthèse audio, très puissante mais plus difficile |
| **ChucK** | ChucK | application | langage où le temps est au cœur du code (Princeton puis Stanford) |

Le même rythme de batterie, dans deux styles différents :

```ruby
# Sonic Pi : les étapes, une à une
live_loop :beat do
  sample :bd_haus
  sleep 0.5
end
```

```javascript
// Strudel / TidalCycles : tout le motif en une ligne
s("bd hh sd hh")
```

L'approche de Sonic Pi ressemble à la programmation qu'on apprend en premier (une instruction après l'autre), ce qui en fait le plus accessible pour débuter. TidalCycles et Strudel sont plus compacts et plus rapides en concert, mais leur notation demande un temps d'adaptation. SuperCollider et ChucK offrent le plus de contrôle sur le son, mais sont plus difficiles à apprendre.

---

## 11. Limites

- **Un projet qui dépend d'une seule personne** : Sam Aaron a écrit plus de 8 000 commits, contre quelques centaines pour les contributeurs suivants. L'avenir du projet repose donc en grande partie sur lui.
- **Les performances** : les effets demandent beaucoup de calcul. Sur un petit ordinateur comme le Raspberry Pi, trop d'effets ou de boucles peuvent faire décrocher le rythme.
- **Ce n'est pas un logiciel de production complet** : il n'y a ni piste de montage, ni table de mixage. Pour produire un morceau fini, il faut enregistrer le résultat ou utiliser le plugin payant dans un DAW.
- **Une syntaxe plus longue** que celle de TidalCycles ou Strudel pour des rythmes complexes.
- **Des changements incompatibles** : la version 5 a modifié certaines commandes, comme le réglage du volume. Certains vieux exemples en ligne ne fonctionnent donc plus de la même façon.
- **Une petite communauté** : il y a moins de ressources que pour un langage courant, et la plupart sont en anglais (même si le tutoriel est traduit en français).

Malgré ces limites, Sonic Pi reste l'un des meilleurs points d'entrée vers le live coding : gratuit, disponible dans un navigateur, et pensé dès le départ pour apprendre.

---

## Sources

- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- TOPLAP, *About* : https://toplap.org/about/
- Notes de version de Sonic Pi (GitHub) : https://github.com/sonic-pi-net/sonic-pi/releases
- Algorave, *About* : https://algorave.com/about/
- Code source de Sonic Pi : https://github.com/sonic-pi-net/sonic-pi
- SuperSonic, démonstration et présentation : https://sonic-pi.net/supersonic/demo.html
- Aaron, S. et Blackwell, A. F. (2013). *From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages*. ACM FARM. https://doi.org/10.1145/2505341.2505346
- Aaron, S., Orchard, D. et Blackwell, A. F. (2014). *Temporal semantics for a live coding language*. ACM FARM. https://doi.org/10.1145/2633638.2633648
- TidalCycles : https://tidalcycles.org/ · Strudel : https://strudel.cc/ · SuperCollider : https://supercollider.github.io/ · ChucK : https://chuck.stanford.edu/
