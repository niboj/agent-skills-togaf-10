---
name: togaf-documenter-entite-moteur
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de moteur TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d objectif ou de but.
---

# Skill : documenter l entite Moteur

## But

Produire une fiche d architecture TOGAF complete pour l entite **Moteur**.

## Quand utiliser

- Quand il faut documenter un moteur strategique ou contextuel dans une cartographie TOGAF.
- Quand l utilisateur veut lier ce moteur a des buts ou a des unites organisationnelles motivees.
- Quand une fiche doit distinguer un moteur d un but ou d un objectif.

## Entrees attendues

- Une source minimale sur le moteur: nom, description ou contexte.
- Si disponible, les buts, moteurs parents ou unites organisationnelles associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les buts, moteurs ou unites organisationnelles.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `01-strategie/moteurs/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le moteur est decrit comme un facteur motivant et non comme un objectif.
- Les relations retenues restent conformes a `references/entite.md`.
- La fiche permet de comprendre ce que le moteur cree ou motive.
- La tracabilite renvoie aux artefacts strategiques connus.

## Sortie attendue

- Une fiche Markdown complete pour un Moteur TOGAF.
- Un contenu exploitable dans la cartographie strategique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un but ou une contrainte, expliciter la distinction.
- Si le contexte motivateur reste vague, le signaler comme limite.
