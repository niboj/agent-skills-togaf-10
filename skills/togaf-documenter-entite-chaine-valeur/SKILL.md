---
name: togaf-documenter-entite-chaine-valeur
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de chaine de valeur TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une simple fiche de processus.
---

# Skill : documenter l entite Chaine de valeur

## But

Produire une fiche d architecture TOGAF complete pour l entite **Chaine de valeur**.

## Quand utiliser

- Quand il faut formaliser une chaine de valeur dans une cartographie TOGAF.
- Quand l utilisateur veut montrer comment des acteurs, capacites metier, cours d action et processus contribuent a cette chaine.
- Quand une fiche doit rendre explicites les dependances de valeur sans basculer dans le detail operationnel.

## Entrees attendues

- Une source minimale sur la chaine de valeur: nom, description ou finalite.
- Si disponible, les acteurs, capacites metier, cours d action et processus associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier si des attributs specifiques sont requis. Si aucun attribut additionnel n est prevu, le signaler explicitement.
4. Documenter uniquement les relations justifiees par la source, notamment avec les acteurs, capacites metier, cours d action et processus.
5. Structurer la fiche selon le gabarit de reference, puis completer la section de tracabilite.
6. Preparer le livrable pour depot dans `02-capacites-et-valeur/chaines-de-valeur/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La chaine de valeur reste distincte d un processus ou d un cours d action.
- Les relations sont conformes a `references/entite.md`.
- Le contenu reste centre sur la creation de valeur plutot que sur le detail procedurier.
- La tracabilite permet de relier la fiche aux artefacts strategiques connus.

## Sortie attendue

- Une fiche Markdown complete pour une Chaine de valeur TOGAF.
- Une vue relationnelle exploitable dans les travaux de capacites et de strategie.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit un flux operationnel plutot qu une chaine de valeur, expliciter le choix de modelisation.
- Si plusieurs acteurs ou processus sont cites sans relation claire, conserver les hypotheses comme telles.
