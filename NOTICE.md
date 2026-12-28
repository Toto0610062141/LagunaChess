# Provenance et licences

LagunaChess est publié sous **GNU GPL v3** (voir `LICENSE`). Voici, partie
par partie, d'où vient chaque composant et dans quelles conditions il est
diffusé.

## Le moteur d'origine (début du fichier `lagunachess.tom`)

Un moteur modulaire complet écrit en TOM à partir de dix prompts
successifs (modèle d'état, génération de coups, recherche alpha-bêta,
évaluation, boucle de jeu), assemblé et vérifié au compilateur tomc. Code
écrit pour ce projet. Il est conservé ligne pour ligne et reste jouable au
clavier (argument `batterie`).

## Le noyau rapide (fin du même fichier)

Ajouté ensuite dans le même fichier : position en plans de bits, recherche
itérative en machine à états, règles complètes (roque, prise en passant,
promotions), lecture FEN et boucle UCI. Code écrit pour ce projet ; les
techniques employées (plans de bits, table de transposition, élagages
classiques) sont des algorithmes publics, réécrits en TOM.

## Le réseau (`reseau_tom.bin`)

Architecture 768 entrées × 4 seaux de roi → 256 × 2 → 8 sorties. Entraîné
sur 155,8 millions de positions calmes tirées de la **base d'évaluations de
Lichess**, publiée en **CC0** (les évaluations proviennent de Stockfish).
Aucune restriction de diffusion sur ces données ; crédit à Lichess pour la
base et à Stockfish pour les évaluations.

## Ce qui n'est pas distribué

Aucun livre d'ouvertures, aucune table de finales Syzygy, aucun corpus
d'entraînement brut. Stockfish 17.1 (GPL v3) a servi d'adversaire pour les
mesures publiées dans le README ; il n'est ni inclus ni requis pour faire
fonctionner le moteur.
