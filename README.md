# Quixo : jeu de plateau en Java

Adaptation du jeu de plateau Quixo en Java, avec un mode contre l'ordinateur et deux stratégies de bot, construite sur le framework pédagogique Boardifier.

> **Code source non publié dans ce dépôt.** Ce dépôt présente le projet en attendant que le code y soit ajouté.

## Contexte

- Projet universitaire de **BUT 1 Informatique** (IUT Nord Franche-Comté), semestre 2, mai – mi-juin 2025.
- SAE regroupant les SAE 2.01 (développement d'une application), 2.02 (exploration algorithmique d'un problème) et 2.06 (organisation d'un travail d'équipe).
- Travail en groupe.

## Le jeu

Quixo se joue sur un plateau de 5 × 5 cubes. Chaque cube a une face croix, une face rond et des faces neutres. À son tour, le joueur prend un cube neutre ou à son symbole sur le bord du plateau, le tourne sur son symbole et le réinsère en poussant une rangée. Le premier qui aligne cinq cubes à son symbole (ligne, colonne ou diagonale) gagne.

## Fonctionnalités

- Menu de départ avec trois modes : joueur contre joueur, joueur contre ordinateur, ordinateur contre ordinateur.
- Deux stratégies de bot programmées pour le mode ordinateur.
- Version en mode console terminée ; interface graphique prévue en JavaFX avec Boardifier.

## Technologies et conception

- Java, JavaFX, framework **Boardifier** (fourni par l'IUT) dont les classes du jeu héritent.
- Architecture **MVC** : le modèle (plateau, cubes, règles), la vue et le contrôleur (actions des joueurs) sont séparés.
- Tests unitaires avec **JUnit** et **Mockito** (par exemple la classe `QuixoStageFactory`, qui initialise le plateau et les cubes).

## Pour en savoir plus

Le projet est détaillé, avec une capture des tests, dans mon portfolio de première année : https://suzdeloffre.github.io/portfolio-BUT1/
