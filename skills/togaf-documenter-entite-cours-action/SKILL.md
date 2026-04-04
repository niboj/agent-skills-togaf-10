---
name: togaf-documenter-entite-cours-action
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de cours d action TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de lot de travail si la demande porte sur l execution projet.
---

# Skill : documenter l entite Cours d action

## But

Produire une fiche d architecture TOGAF complete pour l entite **Cours d action**.

## Quand utiliser

- Quand il faut documenter un cours d action dans une trajectoire strategique ou de transformation.
- Quand l utilisateur veut expliciter ses effets sur les capacites, fonctions, unites organisationnelles, produits ou buts.
- Quand une fiche doit distinguer un cours d action d un projet, d un lot de travail ou d un processus.

## Entrees attendues

- Une source minimale sur le cours d action: nom, description ou finalite.
- Si disponible, les capacites, fonctions, produits, buts ou unites organisationnelles associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les buts, capacites metier, fonctions, unites organisationnelles, produits et chaines de valeur.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `01-strategie/cours-d-action/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le cours d action reste distinct d un objectif, d un lot de travail ou d un processus.
- Les relations sont conformes a `references/entite.md`.
- La fiche permet de comprendre ce que le cours d action influence ou realise.
- La tracabilite relie la fiche aux intentions strategiques connues.

## Sortie attendue

- Une fiche Markdown complete pour un Cours d action TOGAF.
- Un contenu exploitable dans la cartographie strategique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un projet ou un lot de travail, expliciter la distinction retenue.
- Si les effets du cours d action sont incertains, conserver les hypotheses comme telles.
