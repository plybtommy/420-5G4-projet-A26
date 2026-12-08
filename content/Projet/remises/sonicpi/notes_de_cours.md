+++
title = "Notes de cours"
weight = 2
+++

Ici, on va voir comment utiliser [Sonic Pi](https://sonic-pi.net/) pour créer de la musique en écrivant du code, et le modifier pendant que la musique joue. On y retrouve des notions bien connues des informaticiens, comme les boucles, les fonctions et l'exécution en parallèle.

## Qu'est-ce que le live coding

Le **live coding** (programmation en direct) consiste à écrire et modifier un programme **pendant qu'il s'exécute**, devant un public. Le code est projeté sur un écran : on voit le programme changer en même temps qu'on entend la musique évoluer. On le retrouve notamment dans des soirées appelées **Algoraves** (_algorithme_ + _rave_).

**Sonic Pi** est un environnement de live coding musical, gratuit et open source. Son créateur, Sam Aaron, le décrit comme un **instrument dont on joue en écrivant du code**. Conçu au départ pour enseigner l'informatique dans les écoles, il est aussi utilisé en concert.

### Différence Sonic Pi - logiciel de musique classique

Dans un logiciel de musique classique (un _DAW_ comme Ableton Live ou FL Studio), on place des notes et des sons sur une ligne du temps avec la souris, puis on fait jouer le morceau.

Dans Sonic Pi, on **décrit la musique avec du code** : quelle note jouer, combien de temps attendre, combien de fois répéter. Le morceau est un programme. On peut donc utiliser des boucles, des conditions, du hasard ou des fonctions, et surtout modifier le code **sans arrêter la musique**.

### Bref historique

Sonic Pi est développé depuis **2012** par Sam Aaron, alors chercheur à l'**Université de Cambridge**, en collaboration avec la **fondation Raspberry Pi**. Le but : qu'un élève qui entend immédiatement le résultat de son code reste motivé et apprenne la programmation en s'amusant. Aujourd'hui, le projet est **indépendant**, financé par des dons, et plus de 200 personnes ont contribué à son code.

| Version             | Date         | Nouveauté marquante                                                  |
| ------------------- | ------------ | -------------------------------------------------------------------- |
| Débuts              | 2012         | projet de recherche à Cambridge                                      |
| v2.0                | février 2015 | première version publiée sur GitHub                                  |
| v4.0 « Link »       | juillet 2022 | métronome global : synchroniser plusieurs ordinateurs (Ableton Link) |
| v5.0 « SuperSonic » | août 2026    | nouveau moteur audio, version web dans le navigateur                 |

Sonic Pi est vite sorti des écoles : concert au **Royal Albert Hall**, ateliers pour 2 000 enfants dans 10 pays d'Afrique (_Codebus Africa_), festival **Moogfest 2016**, et même à bord de la **Station spatiale internationale** (programme Astro Pi).

### Architecture de Sonic Pi

Sonic Pi est composé de plusieurs parties indépendantes qui communiquent entre elles. Cette séparation permet d'écrire, modifier et exécuter du code pendant que la musique joue, sans interrompre le son.

```
┌──────────────────┐         ┌────────────────────┐         ┌──────────────────┐
│  Interface       │ ──────► │ Serveur            │ ──────► │  Moteur audio    │
│  (l'éditeur)     │         │ (exécute le code)  │         │  (fait le son)   │
└──────────────────┘         └────────────────────┘         └──────────────────┘
```

### L'interface utilisateur

L'interface est la fenêtre visible par l'utilisateur. Elle contient l'éditeur de code, les boutons **Run** et **Stop**, le journal d'exécution (_log_) ainsi que la documentation intégrée.

Lorsqu'on clique sur **Run**, l'interface n'exécute pas directement le programme. Elle envoie simplement le code au serveur de Sonic Pi. Cette séparation permet au moteur audio de continuer à jouer même si l'interface ralentit ou rencontre une erreur.

### Le serveur : le cerveau du système

Le serveur est écrit en Ruby et constitue le cœur de Sonic Pi. Son rôle est d'interpréter le code et de transformer les instructions musicales en événements sonores.

Par exemple :

```ruby
play 60
sleep 1
play 64
```

Le serveur détermine :

- quelle note doit être jouée ;
- à quel moment elle doit être jouée ;
- combien de temps elle doit durer ;
- quels paramètres lui sont associés (volume, synthé, effets, etc.).

Il ne produit pas directement le son. Son travail consiste à préparer les événements musicaux et à les transmettre au moteur audio.

### Le moteur audio

Le moteur audio est responsable de la synthèse et de la lecture des sons. Depuis la version 5, ce moteur s'appelle **SuperSonic**.

Il reçoit les événements préparés par le serveur, génère les ondes sonores correspondantes puis les envoie aux haut-parleurs. Il peut jouer simultanément plusieurs synthés, échantillons et effets, ce qui permet de créer des morceaux complexes en temps réel.

Comme le moteur audio fonctionne indépendamment de l'éditeur, les sons déjà planifiés continuent généralement à être joués même lorsqu'une erreur survient dans le code.

### La communication avec OSC

Les différents composants communiquent grâce à **OSC** (_Open Sound Control_), un protocole réseau largement utilisé dans les systèmes musicaux numériques.

Au lieu d'envoyer un ordre comme :

> Joue cette note maintenant.

le serveur envoie une instruction plus précise :

> Joue cette note exactement à telle heure.

Ce fonctionnement réduit les imprécisions dues aux performances de l'ordinateur et contribue à maintenir un rythme stable.

### Le principe du temps logique

Une caractéristique importante de Sonic Pi est son utilisation d'un **temps logique** (_logical time_). Contrairement à un programme classique, où chaque instruction est exécutée dès qu'elle est rencontrée, Sonic Pi maintient une horloge musicale interne.

Par exemple :

```ruby
play 60
sleep 1
play 64
```

Après le premier `play`, l'instruction `sleep 1` avance l'horloge logique d'un battement. La deuxième note est alors planifiée exactement un battement plus tard.

Cette approche garantit une grande précision rythmique, même lorsque plusieurs boucles ou instruments jouent simultanément.

### La planification anticipée des événements

Pour éviter les retards, Sonic Pi utilise une technique appelée **ahead-of-time scheduling** (planification anticipée).

Le serveur n'attend pas le dernier moment pour envoyer les événements au moteur audio. Il les prépare environ 0,5 seconde à l'avance et leur associe une heure précise d'exécution.

Le processus est le suivant :

1. Le code est exécuté par le serveur.
2. Les événements musicaux sont calculés.
3. Ils sont envoyés au moteur audio.
4. Le moteur joue chaque son à l'instant prévu.

Grâce à cette technique, la musique conserve un rythme régulier même lorsque l'ordinateur effectue d'autres tâches en parallèle.

### Du code à la musique : le cheminement complet

Pour comprendre comment Sonic Pi fonctionne réellement, il est important de voir ce qui se passe entre le moment où l'utilisateur écrit du code et celui où il entend un son dans ses haut-parleurs.

Prenons l'exemple suivant :

```ruby
use_synth :prophet

play :c4
sleep 1
play :e4
```

Lorsque l'utilisateur clique sur **Run**, plusieurs étapes sont exécutées.

#### Étape 1 : envoi du code au serveur

L'éditeur de Sonic Pi ne produit aucun son. Son rôle se limite à permettre l'écriture du programme.

Lorsque l'utilisateur clique sur **Run**, le texte complet du programme est envoyé au serveur Sonic Pi. Celui-ci agit comme un interpréteur spécialisé basé sur Ruby.

#### Étape 2 : analyse du programme

Le serveur lit les instructions les unes après les autres et les transforme en une représentation interne.

Par exemple :

```ruby
play :c4
```

ne signifie pas directement « produire un son ».

Le serveur interprète plutôt cette instruction comme une demande contenant plusieurs informations :

- la note à jouer ;
- le synthé à utiliser ;
- le volume ;
- la durée ;
- le moment exact où l'événement doit se produire.

On peut représenter cette information sous la forme d'une structure de données :

```text
{
  note: :c4,
  synth: :prophet,
  amp: 1,
  temps: 0
}
```

Cette étape ressemble au travail effectué par un compilateur ou un interpréteur lorsqu'il transforme du code source en structures exploitables par la machine.

#### Étape 3 : gestion du temps logique

Lorsque Sonic Pi rencontre une instruction :

```ruby
sleep 1
```

aucun son n'est produit.

Le serveur avance simplement son horloge logique d'un battement.

Par conséquent :

```ruby
play :c4
sleep 1
play :e4
```

devient :

```text
Temps 0 : jouer C4
Temps 1 : jouer E4
```

Le programme est donc converti en une suite d'événements musicaux placés sur une ligne du temps.

#### Étape 4 : création de la file d'événements

Tous les événements calculés sont placés dans une file d'attente (_event queue_).

Cette structure contient l'ensemble des actions qui devront être exécutées dans le futur :

```text
[0.0] Jouer C4
[1.0] Jouer E4
[2.0] Jouer G4
```

Le moteur audio pourra ensuite lire cette file pour connaître les événements à produire.

#### Étape 5 : transmission par OSC

Le serveur transmet les événements musicaux au moteur audio grâce au protocole OSC (_Open Sound Control_).

Plutôt que d'envoyer :

```text
Joue cette note maintenant.
```

il envoie :

```text
Joue cette note à 10,500 secondes.
```

Chaque événement contient donc son heure exacte d'exécution.

Cette approche permet au moteur audio de préparer les sons à l'avance et d'éviter les décalages rythmiques.

#### Étape 6 : génération des ondes sonores

Le moteur audio SuperSonic reçoit les événements et génère les ondes correspondantes.

Par exemple, lorsqu'il reçoit :

```text
Note : C4
Synthé : prophet
```

il calcule les échantillons numériques représentant cette note.

Mathématiquement, une onde sonore est une série de valeurs numériques représentant la pression de l'air à différents instants.

Le moteur audio produit plusieurs milliers de ces valeurs chaque seconde pour créer un signal audio continu.

#### Étape 7 : sortie vers les haut-parleurs

Les échantillons numériques générés par SuperSonic sont transmis à la carte de son de l'ordinateur.

La carte de son convertit alors ces données numériques en signal électrique.

Ce signal est ensuite envoyé :

- aux haut-parleurs ;
- à un casque ;
- ou à une interface audio externe.

C'est à cette étape que la note devient réellement audible.

### Résumé du processus

```text
Code Ruby
    │
    ▼
Interface Sonic Pi
    │
    ▼
Serveur Ruby
    │
    ▼
Analyse des instructions
    │
    ▼
Création d'événements musicaux
    │
    ▼
Planification sur la ligne du temps
    │
    ▼
Transmission via OSC
    │
    ▼
Moteur audio SuperSonic
    │
    ▼
Génération des échantillons audio
    │
    ▼
Carte de son
    │
    ▼
Haut-parleurs
```

On peut comparer ce processus à celui d'un compilateur : un compilateur transforme du code source en instructions machine, tandis que Sonic Pi transforme du code source musical en événements sonores qui seront interprétés par le moteur audio.

### Les threads et l'exécution en parallèle

Chaque `live_loop` est exécutée dans son propre **thread** (fil d'exécution). Cela permet à plusieurs parties du morceau de fonctionner simultanément.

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

Dans cet exemple, la batterie et la basse fonctionnent en parallèle. Chacune possède son propre fil d'exécution tout en restant synchronisée avec les autres boucles.

Cette architecture permet de construire progressivement un morceau en ajoutant ou modifiant des parties sans arrêter la musique.

### Gestion des erreurs

La séparation entre l'interface, le serveur et le moteur audio rend Sonic Pi particulièrement robuste.

Lorsqu'une erreur est présente dans une nouvelle version du code, seules les parties concernées sont affectées. Les autres `live_loop` continuent généralement à jouer normalement.

Cette propriété est essentielle lors d'une performance de live coding devant un public, puisqu'elle évite qu'une erreur mette fin à toute la musique.

Grâce à cette architecture modulaire, Sonic Pi combine les avantages d'un langage de programmation et ceux d'un instrument de musique. L'utilisateur peut modifier son programme en temps réel tandis que le système maintient un rythme précis et une lecture audio continue.

## Installation

Sonic Pi est gratuit et existe en deux versions :

- **Sonic Pi Web** : directement dans le navigateur, sur [sonic-pi.net](https://sonic-pi.net/), sans rien installer. C'est la façon la plus simple de commencer.
- **L'application** : à télécharger sur [sonic-pi.net](https://sonic-pi.net/) pour Windows (`.msi`), macOS (`.dmg`) ou Linux (`.AppImage`). Elle fonctionne sans Internet et donne accès à toutes les fonctions (MIDI, Link, enregistrement).

L'interface contient l'**éditeur de code**, les boutons **Run** (exécuter) et **Stop** (arrêter), le **journal** (_log_), qui affiche les sons joués et les erreurs, et une **aide intégrée** avec le tutoriel complet (traduit en français).

### Premiers tests

#### Hello world

Le plus petit programme Sonic Pi joue une note, attend une seconde, puis en joue une autre :

```ruby
play 60
sleep 1
play 64
```

Cliquez sur **Run** : vous entendez deux notes.

#### Un rythme de batterie

```ruby
4.times do
  sample :bd_haus   # gros kick
  sleep 0.5         # attend un demi-battement
end
```

#### Modifier la musique en direct

```ruby
live_loop :batterie do
  sample :bd_haus
  sleep 0.5
end
```

Pendant que la boucle joue, changez `0.5` pour `0.25` et cliquez de nouveau sur **Run** : le rythme accélère sans que la musique s'arrête. C'est ça, le live coding.

## Les notes et le rythme

Pas besoin d'être musicien : quelques notions suffisent.

**Les notes sont des nombres.** 60 correspond au **do** du milieu du piano. Ajouter 1 monte d'un **demi-ton** (la touche suivante), ajouter 12 monte d'une **octave**. On peut aussi écrire le nom de la note en notation anglaise (C = do, D = ré, E = mi…) suivi du numéro d'octave : `:c4` est la même note que 60.

**Le temps se compte en battements.** `sleep 1` attend un battement. Le tempo par défaut est de 60 battements par minute, et `use_bpm` le change. Comme on écrit des battements et non des secondes, changer la vitesse d'un morceau ne demande qu'une ligne.

**Accords et gammes.** Plusieurs `play` sans `sleep` entre eux sonnent en même temps : c'est un **accord**. Une **gamme** est un ensemble de notes qui sonnent bien ensemble. Sonic Pi fournit `chord` et `scale` pour ne pas avoir à les écrire à la main.

```ruby
use_bpm 120               # deux fois plus vite : sleep 1 dure 0,5 seconde
play chord(:e3, :minor)   # les 3 notes de l'accord de mi mineur, en même temps
```

### Commandes usuelles

- `play 60` : joue la note 60 (do).
- `play :c4` : joue la même note, écrite par son nom.
- `sleep 1` : attend un battement.
- `use_bpm 120` : change le tempo à 120 battements par minute.
- `play chord(:e3, :minor)` : joue un accord.

## Les sons : synthés et échantillons

Il existe deux façons de produire un son :

- `play` joue une note avec un **synthé** (un instrument électronique). `use_synth` choisit le synthé.
- `sample` joue un **échantillon**, un son déjà enregistré (batterie, voix…). Sonic Pi en fournit un grand nombre.

On peut modifier un son en ajoutant des **paramètres** après une virgule, comme `amp:` (le volume, 1 = normal), `release:` (la durée du son) ou `rate:` (la vitesse de lecture d'un échantillon).

```ruby
use_synth :prophet         # change d'instrument
play 50, release: 2        # une note longue
sample :loop_amen, rate: 0.5   # une boucle de batterie, deux fois plus lente
```

### Commandes usuelles

- `use_synth :prophet` : choisit le synthé utilisé par les `play` suivants.
- `sample :bd_haus` : joue un échantillon.
- `play 60, amp: 0.5` : joue une note moins fort.
- `play 60, release: 2` : joue une note plus longue.
- `sample :loop_amen, rate: 0.5` : joue un échantillon plus lentement.

## La programmation dans Sonic Pi

Le langage de Sonic Pi est basé sur **Ruby**. On y retrouve les structures habituelles de la programmation.

**Les boucles.** `4.times do ... end` répète un bloc 4 fois.

**Le hasard.** `choose` choisit un élément au hasard dans une liste. Particularité : ce hasard est **reproductible**. Chaque fois qu'on clique sur _Run_, les mêmes valeurs « au hasard » sortent, donc un morceau sonne pareil sur tous les ordinateurs.

```ruby
4.times do
  play choose([60, 64, 67])   # une note au hasard parmi les trois
  sleep 0.5
end
```

**Les fonctions.** `define` crée une fonction, c'est-à-dire un morceau de musique qu'on peut rejouer en l'appelant par son nom.

```ruby
define :refrain do   # crée une fonction appelée refrain
  play 60
  sleep 0.5
  play 64
end

refrain              # joue le refrain
```

### Commandes usuelles

- `4.times do ... end` : répète un bloc 4 fois.
- `choose([60, 64, 67])` : choisit une valeur au hasard dans la liste.
- `define :nom do ... end` : crée une fonction.

## Les live_loop

Une `live_loop` est une boucle qui tourne **à l'infini** et qui porte un **nom**. C'est la commande la plus importante de Sonic Pi : on peut modifier son code pendant qu'elle joue, cliquer de nouveau sur _Run_, et la nouvelle version remplace l'ancienne **au tour suivant**, sans arrêter la musique.

Une `live_loop` doit toujours contenir un `sleep`. Sinon, elle essaierait de jouer une infinité de sons au même instant, et Sonic Pi l'arrête avec une erreur.

### Plusieurs boucles en même temps

Chaque `live_loop` tourne **en parallèle** des autres (dans son propre _thread_). On peut donc faire jouer plusieurs instruments en même temps, comme un groupe :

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

### Synchroniser les boucles

Une boucle ajoutée en plein morceau peut commencer au mauvais moment. La commande `sync` la fait **attendre le début du prochain tour** d'une autre boucle :

```ruby
live_loop :melodie do
  sync :batterie   # attend la batterie avant de jouer
  play 72
  sleep 1
end
```

### Commandes usuelles

- `live_loop :nom do ... end` : crée une boucle infinie, modifiable pendant qu'elle joue.
- `sync :nom` : attend le prochain tour de la boucle `:nom`.
- **Run** : relance le code ; les `live_loop` modifiées changent au tour suivant.
- **Stop** : arrête toute la musique.

## Les effets

Un **effet** transforme le son, comme une pédale de guitare : réverbération (`:reverb`), écho (`:echo`), distorsion (`:distortion`), etc. On l'applique avec un bloc `with_fx` : tous les sons **à l'intérieur** du bloc passent par l'effet.

```ruby
with_fx :reverb do   # tout ce qui est dans le bloc a de la réverbération
  play 60
  sleep 0.5
  sample :elec_plip
end
```

Les effets demandent beaucoup de calcul. Si on utilise un effet avec une boucle, il vaut mieux mettre la boucle **dans** l'effet que l'effet dans la boucle, sinon un nouvel effet est créé à chaque tour.

### Commandes usuelles

- `with_fx :reverb do ... end` : ajoute de la réverbération.
- `with_fx :echo do ... end` : ajoute de l'écho.
- `with_fx :distortion do ... end` : ajoute de la distorsion.

## Jouer en live avec Sonic Pi

### Devant un public

Le tutoriel recommande de **montrer son écran** au public : cacher son code serait comme jouer de la guitare en cachant ses doigts. Sonic Pi encourage aussi à former un **groupe** : une personne s'occupe de la batterie, une autre de la basse, etc. La version 5 permet en plus d'**enregistrer une session en vidéo**.

### Avec d'autres appareils

Sonic Pi peut aussi communiquer avec du matériel et d'autres logiciels :

- un **clavier ou un synthé MIDI** (le protocole standard des instruments électroniques), pour jouer des notes ou en recevoir ;
- d'autres logiciels, grâce aux messages **OSC** ;
- un **micro ou une guitare**, dont le son passe dans les effets de Sonic Pi.

### En groupe : Ableton Link

Depuis la version 4, Sonic Pi utilise **Ableton Link**, une technologie qui partage le même tempo entre plusieurs ordinateurs du même réseau. Une classe entière peut ainsi jouer comme un orchestre, chacun sur son ordinateur, tous en rythme. Link fonctionne aussi avec plus de 200 logiciels et appareils de musique, comme Ableton Live.

## Cas d'utilisation

| Usage                                | Ce que Sonic Pi apporte                                                                                                                                                                                          |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enseignement de la programmation** | Le résultat s'entend immédiatement, ce qui motive les débutants. Le site officiel propose des leçons gratuites, un guide pour les enseignants, et la fondation Raspberry Pi publie des activités pour la classe. |
| **Ateliers et initiation**           | Avec Sonic Pi Web, il suffit d'un navigateur : rien à installer sur les postes d'un laboratoire.                                                                                                                 |
| **Concerts et Algoraves**            | Le code projeté devient un instrument, seul ou en groupe synchronisé par Link.                                                                                                                                   |
| **Production musicale**              | Le plugin payant (VST3/AU) intègre Sonic Pi dans un logiciel de production musicale (DAW) comme Ableton Live.                                                                                                    |
| **Prototypage musical**              | Essayer rapidement une idée de rythme ou de mélodie, puis la modifier en direct.                                                                                                                                 |
| **Accessibilité**                    | L'application est conçue pour être entièrement utilisable au clavier avec un lecteur d'écran (VoiceOver, NVDA, JAWS).                                                                                            |

Sonic Pi a aussi ses limites : le projet repose en grande partie sur une seule personne (Sam Aaron a écrit plus de 8 000 commits), les effets demandent beaucoup de calcul sur un petit ordinateur, et ce n'est pas un logiciel de production complet (pas de ligne du temps ni de table de mixage).

## Alternatives à Sonic Pi

Il existe plusieurs autres outils de live coding musical, voici les plus connus :

1. **TidalCycles** : écrit en Haskell, il utilise SuperCollider pour produire le son. Au lieu d'écrire les étapes une à une, on décrit un **motif** répété en une seule ligne.
2. **Strudel** : la version web de TidalCycles, en JavaScript, directement dans le navigateur.
3. **SuperCollider** : une plateforme complète de synthèse audio avec son propre langage, très puissante mais plus difficile à apprendre.
4. **ChucK** : un langage où le temps est au cœur du code, créé à Princeton puis développé à Stanford.

Le même rythme de batterie, dans Sonic Pi et dans Strudel :

```ruby
# Sonic Pi : les étapes, une à une
live_loop :beat do
  sample :bd_haus
  sleep 0.5
end
```

```javascript
// Strudel : tout le motif en une ligne
s("bd hh sd hh");
```

L'approche de Sonic Pi ressemble à la programmation qu'on apprend en premier (une instruction après l'autre), ce qui en fait le plus accessible pour débuter. TidalCycles et Strudel sont plus compacts et plus rapides en concert, mais leur notation demande un temps d'adaptation.

## Source

- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- Notes de version de Sonic Pi (GitHub) : https://github.com/sonic-pi-net/sonic-pi/releases
- Algorave, _About_ : https://algorave.com/about/
- Code source de Sonic Pi : https://github.com/sonic-pi-net/sonic-pi
- SuperSonic, démonstration et présentation : https://sonic-pi.net/supersonic/demo.html
- Aaron, S. et Blackwell, A. F. (2013). _From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages_. ACM FARM. https://doi.org/10.1145/2505341.2505346
- Aaron, S., Orchard, D. et Blackwell, A. F. (2014). _Temporal semantics for a live coding language_. ACM FARM. https://doi.org/10.1145/2633638.2633648
- TidalCycles : https://tidalcycles.org/ · Strudel : https://strudel.cc/ · SuperCollider : https://supercollider.github.io/ · ChucK : https://chuck.stanford.edu/
