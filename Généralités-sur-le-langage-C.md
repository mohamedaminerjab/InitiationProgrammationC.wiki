Welcome to the InitiationProgrammationC wiki!

# Programmer en langage C

## Création d'un programme en langage C

La manière de développer et d'utiliser un programme en langage C dépend naturellement de l'"environnement de programmation"
dans lequel vous travaillez. Nous vous fournissons ici quelques indications générales (s'appliquant à n'importe quel environnement)
concernant ce que l'on pourrait appeler les grandes étapes de la création d'un programme, à savoir : édition, compilation et édition de
liens.
### L'édition du programme
L'édition du programme (on dit aussi parfois "saisie") consiste à créer, à partir d'un clavier, tout ou partie du texte d'un programme :
on parle alors de "programme source".
En général, ce texte sera conservé dans un fichier que l'on nommera "fichier source".

Chaque système possède ses propres conventions de dénomination des fichiers (par exemple : noms d'au plus 14 caractères sous
UNIX, noms d'au plus 8 caractères sous DOS).

En général, un fichier peut, en plus de son nom, être caractérisé par un groupe de caractères (généralement 3) qu'on appelle une "extension" (ou, parfois un "type") ; la plupart du temps, en langage C, les fichiers source porteront l'extension C (c'est le cas sous DOS et sous UNIX).
### La compilation
Elle consiste à traduire le programme source (ou le contenu d'un fichier source) en langage machine, en faisant appel à un
programme nommé compilateur. En langage C, compte tenu de l'existence d'un préprocesseur, cette opération de compilation
comporte en fait deux étapes :
- traitement par le préprocesseur : ce dernier exécute simplement les directives qui le concernent (il les reconnaît au fait
qu'elles commencent par un caractère #). Il produit, en résultat, un programme source en langage C "pur".
Notez bien qu'il s'agit toujours d'un vrai texte, au même titre qu'un programme source : la plupart des environnements de programmation vous
permettent d'ailleurs, si vous le souhaitez, de connaître le résultat fourni par le préprocesseur.
- compilation proprement dite, c'est-à-dire traduction en langage machine du texte en langage C fourni par le préprocesseur.

Le résultat de compilation porte le nom de module objet.

### L'édition de liens

Le module objet créé par le compilateur n'est pas directement exécutable. Il lui manque, au moins, les différents modules objet
correspondant aux fonctions prédéfinies (on dit aussi "fonctions standard") utilisées par votre programme (comme printf, scanf,
sqrt).
C'est effectivement le rôle de l'éditeur de liens que d'aller rechercher dans la "bibliothèque standard" les modules objet nécessaires.
Notez que cette bibliothèque est une collection de modules objet organisée, suivant l'implémentation concernée, en un ou plusieurs
fichiers.
Le résultat de l'édition de liens est ce que l'on nomme un "programme exécutable", c'est-à-dire un ensemble autonome d'instructions
en langage machine.

Si ce programme exécutable est rangé dans un fichier, il pourra ultérieurement être exécuté sans qu'il soit
nécessaire de faire appel à un quelconque composant de l'environnement de programmation en C.
