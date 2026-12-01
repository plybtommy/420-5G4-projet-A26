+++
title = "Notes de cours"
weight = 2
+++

## 1. Introduction

Le **live coding** (programmation en direct) consiste à écrire et modifier un programme **pendant qu'il s'exécute**, devant un public. Le code est projeté sur un écran : on voit le programme changer en même temps qu'on entend la musique évoluer. Cette pratique est portée depuis 2004 par la communauté **TOPLAP**, et on la retrouve dans des soirées appelées **Algoraves** (*algorithme* + *rave*).

**Sonic Pi** est un environnement de live coding musical, gratuit et open source. Son créateur, Sam Aaron, le décrit comme un **instrument dont on joue en écrivant du code**. Conçu au départ pour enseigner l'informatique dans les écoles, il est aussi utilisé en concert. Derrière chaque son, on retrouve des notions bien connues des informaticiens : boucles, fonctions, listes, threads et synchronisation.

Voici le plus petit programme Sonic Pi : il joue une note, attend une seconde, puis en joue une autre.

```ruby
play 60
sleep 1
play 64
```

Sonic Pi fonctionne sur Windows, macOS et Linux, et directement dans un navigateur avec **Sonic Pi Web**, sans installation.

Ces notes présentent l'histoire et l'architecture de Sonic Pi, les notions de musique nécessaires, le langage, puis sa notion la plus importante : la **gestion du temps et de la concurrence**. Elles se terminent par les cas d'utilisation, une comparaison avec d'autres outils et les limites de la technologie.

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

## 3. Architecture

Sonic Pi est composé de trois programmes qui communiquent entre eux :

```
┌──────────────────┐   OSC   ┌────────────────────┐   OSC   ┌──────────────────┐
│  Interface (GUI) │ ──────► │ Serveur du langage │ ──────► │  Moteur audio    │
│  C++ / Qt        │ ◄────── │ Ruby               │         │  SuperSonic      │
└──────────────────┘         └────────────────────┘         └──────────────────┘
```

1. **L'interface graphique** (C++ et Qt) contient l'éditeur, l'aide et le journal. Elle ne produit aucun son : quand on clique sur *Run*, elle envoie le code au serveur.
2. **Le serveur du langage** (Ruby) exécute le code, gère les boucles et les threads, et calcule **à quel moment** chaque son doit être joué.
3. **Le moteur audio** produit le son. Depuis la version 5, c'est **SuperSonic**, un portage de *scsynth* (le moteur de SuperCollider utilisé auparavant).

Grâce à ce découpage, une erreur n'arrête que la partie du programme concernée : le reste continue de jouer, ce qui est essentiel en concert.

Les composants communiquent avec **OSC** (*Open Sound Control*), un protocole réseau léger du monde musical, transporté par UDP. Chaque message peut porter un **horodatage** : le serveur envoie les sons un peu à l'avance (0,5 seconde par défaut) avec l'instant exact où ils doivent être joués. C'est ce qui rend le timing précis.

**Sonic Pi Web** reprend la même logique dans le navigateur : le langage tourne avec **mruby compilé en WebAssembly**, et SuperSonic produit le son dans un **AudioWorklet** (un fil d'exécution audio prioritaire). Pour garantir le même son partout, l'équipe utilise le serveur Ruby comme **oracle** : plus de 500 programmes de test comparent les messages OSC envoyés par chaque version.

---

## 4. Les notions de musique minimales

Pas besoin d'être musicien : quelques notions suffisent.

**Les notes sont des nombres.** 60 correspond au **do** du milieu du piano. Ajouter 1 monte d'un **demi-ton** (la touche suivante), ajouter 12 monte d'une **octave**. On peut aussi écrire le nom de la note en notation anglaise (C = do, D = ré…) : `:c4`, `:fs3` (fa dièse), `:eb3` (mi bémol). Le symbole `:r` représente un silence.

```ruby
play 60      # do de la 4e octave
play :c4     # la même note, écrite par son nom
play :fs3    # fa dièse de la 3e octave
```

**Le temps se compte en battements.** `sleep 1` attend un battement. Le tempo par défaut est de 60 battements par minute, et `use_bpm` le change. Comme on écrit des battements et non des secondes, changer le tempo d'un morceau ne demande qu'une ligne.

**Accords et gammes.** Plusieurs `play` sans `sleep` entre eux sonnent en même temps : c'est un **accord**. Une **gamme** est un ensemble de notes qui sonnent bien ensemble. Choisir une note au hasard dans une gamme donne presque toujours un bon résultat.

```ruby
use_bpm 120                                  # un battement = 0,5 seconde
play chord(:e3, :minor)                      # accord de mi mineur
sleep 1
play_pattern_timed scale(:c3, :major), 0.25  # gamme de do majeur
```

---

## 5. Le langage

Le langage de Sonic Pi est basé sur **Ruby** : on y retrouve les variables, les boucles, les listes et les fonctions, auxquelles s'ajoutent des commandes musicales.

### Synthés et échantillons

- `play` joue une note avec un **synthé** (un instrument électronique qui calcule le son). `use_synth` change de synthé : `:saw`, `:prophet`, `:tb303`…
- `sample` joue un **échantillon**, un son enregistré à l'avance (batterie, voix, ambiance). Sonic Pi en fournit un grand nombre.

```ruby
use_synth :tb303
play 38
sample :bd_haus      # un coup de grosse caisse
```

### Les paramètres

Chaque son accepte des **paramètres nommés**, écrits `nom: valeur` après une virgule :

| Paramètre | Rôle |
|---|---|
| `amp:` | volume (0 = silence, 1 = normal) |
| `pan:` | position stéréo (-1 = gauche, 1 = droite) |
| `attack:` / `release:` | durée de la montée et de la fin du son |
| `cutoff:` | filtre : son plus sourd ou plus brillant |
| `rate:` | vitesse de lecture d'un échantillon (négatif = à l'envers) |

```ruby
play 60, amp: 0.5, release: 2
sample :loop_amen, rate: 0.5
```

### Boucles et hasard

`4.times do ... end` répète un bloc, `loop do ... end` le répète à l'infini. Une boucle infinie doit **toujours** contenir un `sleep`, sinon elle essaierait de jouer une infinité de sons au même instant.

`rrand(min, max)` donne un nombre au hasard et `choose` un élément au hasard dans une liste. Ce hasard est **reproductible** : chaque *Run* produit la même suite de valeurs, donc un morceau sonne pareil sur tous les ordinateurs. `use_random_seed` change cette suite.

```ruby
8.times do
  play choose([60, 65, 72]), amp: rrand(0.3, 1)
  sleep 0.25
end
```

### Anneaux et `tick`

Un **anneau** (*ring*) est une liste circulaire : après le dernier élément, on revient au premier. Les résultats de `scale` et `chord` sont des anneaux. La méthode `.tick` lit l'élément suivant à chaque appel, sans gérer de compteur à la main.

```ruby
notes = (ring 52, 55, 59)
notes[3]   # 52 : on est revenu au début

8.times do
  play (scale :e3, :minor_pentatonic).tick
  sleep 0.125
end
```

### Les fonctions

`define` crée une fonction réutilisable, avec ou sans paramètres, pour découper un morceau en parties nommées.

```ruby
define :accords do |base|
  2.times do
    play chord(base, :minor), release: 0.3
    sleep 0.5
  end
end

accords :e3
accords :a3
```

---

## 6. Le temps et la concurrence

C'est la partie la plus « informatique » de Sonic Pi : en musique, une note jouée trop tôt est aussi fausse qu'une note jouée trop tard.

### Le temps virtuel

Dans la version 1 de Sonic Pi, `sleep` bloquait simplement le programme pendant la durée demandée. Le problème : le temps de calcul entre deux `sleep` s'ajoutait à chaque tour, et la musique se décalait peu à peu, surtout avec plusieurs threads.

Depuis la version 2.0, chaque thread possède un **temps virtuel**. `sleep 1` ne veut plus dire « attends une seconde », mais « avance le temps virtuel d'un battement ». Les sons sont horodatés avec ce temps virtuel et envoyés au moteur audio en avance (section 3). Le temps de calcul n'a donc plus d'effet sur le rythme, ce qui rend le timing exact. Ce modèle est décrit formellement dans un article de Sam Aaron, Dominic Orchard et Alan Blackwell (2014).

### `live_loop` : la boucle du live coding

Une `live_loop` est une boucle infinie **nommée**, qui tourne dans son propre thread. Quand on modifie son code et qu'on clique de nouveau sur *Run*, la nouvelle version remplace l'ancienne **au tour suivant**, sans arrêter la musique ni perdre le rythme. C'est la commande centrale du live coding avec Sonic Pi.

```ruby
live_loop :batterie do
  sample :bd_haus
  sleep 0.5
end

live_loop :basse do
  use_synth :tb303
  play :e1, release: 0.3, cutoff: rrand(60, 110)
  sleep 0.25
end
```

Les deux boucles jouent **en même temps**, chacune dans son thread. Comme pour `loop`, une `live_loop` doit contenir un `sleep` : sinon, Sonic Pi l'arrête et affiche une erreur. La commande `in_thread` permet aussi de créer un thread sans boucle.

### Synchroniser les threads : `cue` et `sync`

Une boucle lancée après les autres n'est pas forcément en phase avec elles. Sonic Pi offre un mécanisme de signaux :

- `cue :nom` envoie un signal à tous les threads ;
- `sync :nom` **met le thread en attente** jusqu'au prochain signal de ce nom, puis il reprend en adoptant le temps du thread qui a envoyé le signal.

Chaque `live_loop` envoie automatiquement un `cue` portant son nom à chaque tour. On peut donc caler une boucle sur une autre :

```ruby
live_loop :melodie do
  sync :batterie     # attend le début d'un tour de la batterie
  play (scale :e3, :minor_pentatonic).tick
  sleep 0.5
end
```

### Partager des données : `set` et `get`

Partager une variable entre deux threads crée une **condition de course** (*race condition*) : le résultat dépend du thread qui modifie la variable en premier, et change d'une exécution à l'autre. Sonic Pi propose plutôt une mémoire partagée appelée **Time State** : `set :cle, valeur` enregistre une valeur, et `get[:cle]` la lit. Ce système est sûr entre les threads et reste **déterministe** : le programme sonne toujours pareil.

```ruby
set :note, :e3
live_loop :lecteur do
  play get[:note]
  sleep 1
end
```

---

## 7. Effets et contrôle

### Les effets : `with_fx`

Un **effet** (*FX*) transforme le son, comme une pédale de guitare : réverbération (`:reverb`), écho (`:echo`), distorsion (`:distortion`), etc. On l'applique avec un bloc `with_fx ... do ... end` : seuls les sons **à l'intérieur** du bloc passent par l'effet. Les effets acceptent aussi des paramètres, comme `phase:` (durée d'un écho) ou `mix:` (dosage de l'effet).

On peut **imbriquer** les blocs pour enchaîner plusieurs effets :

```ruby
with_fx :reverb do
  with_fx :echo, phase: 0.5 do
    play 50
    sleep 0.5
    sample :elec_plip
  end
end
```

Attention aux performances : un `with_fx` placé **dans** une boucle crée un nouvel effet à chaque tour, ce qui demande beaucoup de calcul. Il vaut mieux placer la boucle **dans** le bloc d'effet.

### Modifier un son qui joue : `control`

`play` retourne une référence vers le son en cours. La commande `control` modifie ses paramètres **pendant qu'il joue**. Pour une transition progressive plutôt qu'un saut, chaque paramètre a une version `_slide`, qui donne la durée de la transition en battements.

```ruby
s = play 60, release: 5, note_slide: 1
sleep 1
control s, note: 65   # glisse vers la note 65 en un battement
```

`control` fonctionne aussi sur un effet, en récupérant sa référence avec `with_fx :reverb do |r|`, puis `control r, mix: 0.9`.

---

## 8. Le live coding en pratique

### Jouer devant un public

Le tutoriel recommande de **montrer son écran** au public : cacher son code serait comme jouer de la guitare en cachant ses doigts. Sonic Pi encourage aussi à former un **groupe** : une personne s'occupe de la batterie, une autre de la basse, etc. La version 5 permet en plus d'**enregistrer une session en vidéo** (fenêtre et son), sur macOS et Windows.

### Communiquer avec d'autres appareils

Sonic Pi peut contrôler, ou être contrôlé par, du matériel et d'autres logiciels :

- **MIDI**, le protocole standard des instruments électroniques : `midi_note_on` ou `midi` envoie une note vers un clavier ou un synthé externe, et `sync "/midi:.../note_on"` attend une note jouée sur un clavier branché ;
- **OSC** (voir la section 3) : Sonic Pi écoute par défaut sur le port **4560** et reçoit les messages avec `sync "/osc*/..."`. Il en envoie avec `use_osc` et `osc` ;
- **l'entrée audio** : `live_audio` fait passer un vrai instrument ou un micro dans les effets de Sonic Pi.

```ruby
live_loop :clavier do
  note, velocity = sync "/midi*/note_on"   # attend une touche du clavier MIDI
  play note, amp: velocity / 127.0
end
```

### Jouer en synchronisation : Ableton Link

Depuis la version 4, le tempo de Sonic Pi repose sur **Ableton Link**, une technologie open source qui synchronise le tempo de plusieurs ordinateurs sur le même réseau. Avec `use_bpm :link`, une boucle suit ce métronome partagé, et `set_link_bpm!` change le tempo pour **tous** les participants. Une classe entière peut ainsi jouer comme un orchestre. Link fonctionne aussi avec plus de 200 logiciels et appareils compatibles, comme Ableton Live.

La version 5 ajoute `use_bpm :midi` pour suivre une horloge MIDI externe, et `link_audio` pour recevoir le son d'un autre appareil Link.

---

## 9. Cas d'utilisation

| Usage | Ce que Sonic Pi apporte |
|---|---|
| **Enseignement de la programmation** | Le résultat s'entend immédiatement, ce qui motive les débutants. Le site officiel propose des leçons gratuites, un guide pour les enseignants, et la fondation Raspberry Pi publie des activités pour la classe. |
| **Ateliers et initiation** | Avec Sonic Pi Web, il suffit d'un navigateur : rien à installer sur les postes d'un laboratoire. |
| **Concerts et Algoraves** | Le code projeté devient un instrument, seul ou en groupe synchronisé par Link. |
| **Production musicale** | Le plugin payant (VST3/AU) intègre Sonic Pi dans un logiciel de production musicale (DAW) comme Ableton Live, pour générer des sons ou des notes MIDI à partir de code. |
| **Prototypage musical** | Essayer rapidement une idée de rythme ou de mélodie, puis la modifier en direct. |
| **Accessibilité** | L'application est conçue pour être entièrement utilisable au clavier avec un lecteur d'écran (VoiceOver, NVDA, JAWS). |

Pour un cours d'informatique, Sonic Pi est surtout un moyen concret d'enseigner des notions abstraites : une boucle s'entend, un thread est une piste qui joue en parallèle, et une condition de course devient un rythme qui change d'une exécution à l'autre.

---

## 10. Comparaison avec d'autres outils

| Outil | Langage | Où il tourne | Approche |
|---|---|---|---|
| **Sonic Pi** | Ruby (DSL) | application et navigateur | code impératif : `play`, `sleep`, boucles et threads |
| **TidalCycles** | Haskell | application, avec SuperCollider (SuperDirt) pour le son | **motifs** (*patterns*) : on décrit des cycles répétés en une ligne |
| **Strudel** | JavaScript | navigateur | portage de TidalCycles pour le web |
| **SuperCollider** | sclang | application | plateforme complète de synthèse audio, très puissante mais plus difficile |
| **ChucK** | ChucK | application | langage *strongly-timed* : le temps est une valeur du langage (Princeton puis Stanford) |

Sonic Pi et TidalCycles représentent deux façons de penser :

```ruby
# Sonic Pi : on décrit les étapes, une à une
live_loop :beat do
  sample :bd_haus
  sleep 0.5
end
```

```javascript
// Strudel / TidalCycles : on décrit le motif complet d'un cycle
s("bd hh sd hh")
```

L'approche de Sonic Pi ressemble à la programmation qu'on apprend en premier (une instruction après l'autre), ce qui en fait le plus accessible pour débuter. TidalCycles et Strudel sont plus compacts, et donc plus rapides pour faire évoluer un rythme en concert, mais leur notation demande un temps d'adaptation. SuperCollider et ChucK offrent le plus de contrôle sur le son, au prix d'une courbe d'apprentissage plus raide.

---

## 11. Limites

- **Un projet qui dépend d'une seule personne** : Sam Aaron a écrit plus de 8 000 commits, contre quelques centaines pour les contributeurs suivants. L'avenir du projet repose donc en grande partie sur lui.
- **Les performances** : les effets demandent beaucoup de calcul. Sur un petit ordinateur comme le Raspberry Pi, trop d'effets ou de boucles peuvent faire décrocher le rythme (voir la section 7).
- **Ce n'est pas un logiciel de production complet** : il n'y a ni piste de montage, ni table de mixage. Pour produire un morceau fini, il faut enregistrer le résultat ou utiliser le plugin payant dans un DAW.
- **Une syntaxe plus longue** que celle de TidalCycles ou Strudel pour des rythmes complexes.
- **Des changements incompatibles** : la version 5 a par exemple changé l'échelle de `set_volume!` (de 0-5 à 0-1). Certains vieux exemples en ligne ne fonctionnent donc plus de la même façon.
- **Une petite communauté** : il y a moins de ressources que pour un langage courant, et la plupart des ressources sont en anglais (même si le tutoriel est traduit en français).

Malgré ces limites, Sonic Pi reste l'un des meilleurs points d'entrée vers le live coding : gratuit, disponible dans un navigateur, et pensé dès le départ pour apprendre.

---

## Sources

- Sonic Pi, site officiel et tutoriel intégré : https://sonic-pi.net/ et https://sonic-pi.net/tutorial.html
- TOPLAP, *About* : https://toplap.org/about/
- Notes de version de Sonic Pi (GitHub) : https://github.com/sonic-pi-net/sonic-pi/releases
- Algorave, *About* : https://algorave.com/about/
- Code source de Sonic Pi, notamment `BUILD-WEB.md` et `app/web/README.md` : https://github.com/sonic-pi-net/sonic-pi
- SuperSonic, démonstration et présentation : https://sonic-pi.net/supersonic/demo.html
- Aaron, S. et Blackwell, A. F. (2013). *From Sonic Pi to Overtone: creative musical experiences with domain-specific and functional languages*. ACM FARM. https://doi.org/10.1145/2505341.2505346
- TidalCycles : https://tidalcycles.org/ · Strudel : https://strudel.cc/ · SuperCollider : https://supercollider.github.io/ · ChucK : https://chuck.stanford.edu/
- Aaron, S., Orchard, D. et Blackwell, A. F. (2014). *Temporal semantics for a live coding language*. ACM FARM. https://doi.org/10.1145/2633638.2633648
