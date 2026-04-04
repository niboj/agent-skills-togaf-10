---
name: togaf-documenter-entite-objectif
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d objectif TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de but si la demande porte sur l intention generale plutot que sur une cible mesurable.
---

# Skill : documenter l entite Objectif

## But

Produire une fiche d architecture TOGAF complete pour l entite **Objectif**.

## Quand utiliser

- Quand il faut documenter un objectif operationnel ou strategique dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a un but, a une mesure ou a une decomposition d objectifs.
- Quand une fiche doit distinguer clairement l objectif du moteur ou du but.

## Entrees attendues

- Une source minimale sur l objectif: nom, description ou cible.
- Si disponible, les mesures, buts ou objectifs parents et enfants associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les buts, mesures et objectifs.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `01-strategie/objectifs-operatoires/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L objectif est formule comme un resultat vise et non comme une motivation.
- Les relations retenues restent conformes a `references/entite.md`.
- La fiche permet de comprendre comment l objectif est mesure ou rattache a un but.
- La tracabilite renvoie aux artefacts strategiques connus.

## Sortie attendue

- Une fiche Markdown complete pour un Objectif TOGAF.
- Un contenu exploitable dans la cartographie strategique et le pilotage.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un but ou une mesure, expliciter la distinction.
- Si la cible n est pas suffisamment definie, le mentionner explicitement.
