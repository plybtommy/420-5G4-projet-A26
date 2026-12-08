# Atelier - Créer une musique avec Sonic Pi

<br><br>

## Présentation

Dans cet atelier, vous allez découvrir Sonic Pi en réalisant progressivement votre propre composition musicale.

L'objectif n'est pas de reproduire exactement un exemple, mais d'expérimenter les différentes fonctionnalités étudiées dans les notes de cours afin de comprendre comment le code peut être utilisé pour créer et modifier de la musique en temps réel.

Temps estimé : **2 à 3 heures**

<br><br>

## Objectifs

À la fin de cet atelier, vous serez capable de :

- installer et utiliser Sonic Pi ;
- exécuter un programme musical ;
- utiliser des notes et des rythmes ;
- construire une mélodie ;
- utiliser des boucles et des fonctions ;
- exécuter plusieurs boucles en parallèle ;
- appliquer des effets ;
- modifier une musique en direct grâce au live coding.

<br><br>

# Partie 1 - Installation et découverte de l'environnement

### Objectif

Installer Sonic Pi et vérifier que le logiciel fonctionne correctement.

### 1. Télécharger Sonic Pi

1. Ouvrir un navigateur Web.
2. Aller sur le site officiel de Sonic Pi :

   https://sonic-pi.net

3. Cliquer sur **Download**.
4. Télécharger la version correspondant à votre système d'exploitation :
   - Windows (.msi)
   - macOS (.dmg)
   - Linux (.AppImage)

### 2. Installer Sonic Pi

#### Sous Windows

1. Double-cliquer sur le fichier `.msi` téléchargé.
2. Cliquer sur **Next**.
3. Accepter les conditions d'utilisation.
4. Cliquer sur **Install**.
5. Attendre la fin de l'installation.
6. Cliquer sur **Finish**.

#### Sous macOS

1. Ouvrir le fichier `.dmg`.
2. Glisser l'icône Sonic Pi dans le dossier **Applications**.
3. Ouvrir le dossier Applications.
4. Lancer Sonic Pi.

#### Sous Linux

1. Rendre le fichier `.AppImage` exécutable.
2. Double-cliquer sur le fichier téléchargé.
3. Lancer Sonic Pi.

### 3. Premier démarrage

1. Ouvrir Sonic Pi.
2. Attendre le chargement complet du logiciel.
3. Vérifier que l'éditeur de code apparaît.

Vous devriez voir :

- un éditeur de code au centre ;
- le bouton **Run** ;
- le bouton **Stop** ;
- le panneau **Help** ;
- le journal d'exécution (Log).

### 4. Vérification de l'installation

Saisir le programme suivant :

```ruby
play 60
```

Cliquer sur **Run**.

# Partie 2 - Créer sa première musique

Durée estimée : 45 à 60 minutes

<br><br>

## Objectif

Créer progressivement une première composition musicale dans Sonic Pi en explorant les notions de notes, de rythme et de synthés.

<br><br>

### Étape 1 - Jouer une première note

Dans l'éditeur Sonic Pi, saisissez le programme suivant :

```ruby
play 60
```

Cliquez sur **Run**.

Vous devriez entendre une note.

<br><br>

### Étape 2 - Construire une courte mélodie

Ajoutez maintenant plusieurs notes.

Essayez de créer une mélodie comportant :

- au moins 4 notes ;
- une pause entre chaque note.

Vous pouvez utiliser les valeurs suivantes :

| Note    | Valeur |
| ------- | ------ |
| Do      | 60     |
| Ré      | 62     |
| Mi      | 64     |
| Fa      | 65     |
| Sol     | 67     |
| La      | 69     |
| Si      | 71     |
| Do aigu | 72     |

<br><br>

### Exemple de résultat attendu

La mélodie doit contenir plusieurs notes qui s'enchaînent de façon audible.

Il n'est pas nécessaire qu'elle ressemble à une chanson connue.

<br><br>

### Étape 3 - Personnaliser le rythme

Ajoutez maintenant des pauses de durées différentes.

Essayez :

- des pauses courtes ;
- des pauses longues ;
- un mélange des deux.

<br><br>

### Étape 4 - Modifier le tempo

Ajoutez la commande :

```ruby
use_bpm
```

Consultez les notes de cours afin de déterminer comment utiliser cette commande.

Essayez ensuite plusieurs valeurs :

- 60 BPM
- 90 BPM
- 120 BPM
- 180 BPM

<br><br>

### Étape 5 - Trouver un instrument

Sonic Pi contient plusieurs synthés.

À l'aide de la documentation intégrée ou des notes de cours, essayez au moins trois synthés différents.

Pour chacun :

- exécutez votre mélodie ;
- prenez quelques notes sur le résultat obtenu.

<br><br>

| Synthé | Description |
| ------ | ----------- |
|        |             |
|        |             |
|        |             |

<br><br>

### Validation

Faites écouter votre mélodie à un collègue ou à l'enseignant.

Vérifiez que :

- la musique se joue correctement ;
- aucune erreur n'apparaît dans le journal d'exécution ;
- la mélodie contient plusieurs notes distinctes.
