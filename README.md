# LagunaChess

Moteur d'échecs UCI écrit en **TOM** (langage maison, compilateur tomc 2.0.0).

LagunaChess a une histoire particulière : son fichier source contient, en
premier, un petit moteur modulaire complet écrit à partir de dix prompts
successifs (état, génération de coups, recherche alpha-bêta, évaluation,
boucle de jeu) — ce code d'origine est conservé **ligne pour ligne** et reste
jouable au clavier (argument `batterie`). À la fin du même fichier, un noyau
rapide ajouté ensuite prend le relais dès que le moteur est lancé sans
argument : position en plans de bits, recherche itérative, règles complètes
(roque, prise en passant, promotions) et évaluation par réseau de neurones.

## Le réseau

`reseau_tom.bin` — architecture 768 entrées × 4 seaux de roi → 256 × 2 →
8 sorties. Entraîné sur 155,8 millions de positions calmes tirées de la base
d'évaluations de Lichess (données CC0 ; les évaluations proviennent de
Stockfish). Le fichier doit se trouver dans le dossier courant au lancement
(les binaires des releases l'ont embarqué : aucun fichier à côté).

## Construire

    tomc build lagunachess.tom --link arret.c -o LagunaChess

Le compagnon `arret.c` (lié par `--link`, module TOM `arret.tom`) fournit
le canal d'arrêt UCI : un fil lecteur prend l'entrée standard, et la
recherche s'interrompt dès qu'un `stop` arrive (quelques millisecondes),
au lieu d'attendre la fin de son budget. Pour Android (arm64, statique
musl, réseau embarqué) :

    sh android/construire-android.sh <tomc> <sysroot-musl-arm64>

Le moteur répond alors en UCI : `id name LagunaChess`.

## Mesures (décembre 2026)

Contre Stockfish 17.1 réglé à `UCI_Elo 3000`, un fil, 10 s + 0,1 s :

- +104 Elo sur 120 parties, mesuré sur la machine de développement ;
- −61 Elo sur 40 parties (intervalle [−134 ; +6]) lors d'une vérification
  indépendante sur une machine plus lente.

L'échelle `UCI_Elo` de Stockfish est étalonnée à cadence plus lente : ce
n'est pas un classement CCRL. Disons-le simplement : LagunaChess joue dans
le voisinage des 3 000 Elo dans ces conditions.

## Plateformes

- Linux x86-64 (binaire dans les releases, réseau embarqué)
- Android arm64 (binaire statique musl dans les releases, pour DroidFish :
  copier le fichier dans `DroidFish/uci` et le choisir comme moteur)

## Licence

GNU GPL v3 — voir `LICENSE`, et `NOTICE.md` pour la provenance détaillée de
chaque composant (moteur d'origine, noyau, réseau et ses données).

Auteur : Thomas. Le langage TOM : https://github.com/Toto0610062141/TOM
