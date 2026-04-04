---
name: togaf-documenter-entite-principe
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de principe TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de contrainte ou d exigence.
---

# Skill : documenter l entite Principe

## But

Produire une fiche d architecture TOGAF complete pour l entite **Principe**.

## Quand utiliser

- Quand il faut formaliser un principe d architecture ou de gouvernance.
- Quand l utilisateur veut documenter la categorie, la priorite et l enonce d un principe.
- Quand une fiche doit distinguer le principe d une exigence, d une contrainte ou d une hypothese.

## Entrees attendues

- Une source minimale sur le principe: nom, description ou contexte.
- Si disponible, la categorie, la priorite et l enonce du principe.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles, en priorite la categorie, la priorite et l enonce du principe.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/principes/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le principe est formule comme une regle directrice stable.
- La fiche ne confond pas principe, exigence et contrainte.
- Aucune relation n est inventee sans reference explicite.
- La tracabilite permet de retrouver le cadre directeur ou la decision d origine.

## Sortie attendue

- Une fiche Markdown complete pour un Principe TOGAF.
- Un contenu exploitable pour la gouvernance d architecture.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source ne contient pas un enonce clair du principe, le signaler explicitement.
- Si la priorite n est pas connue, ne pas l inventer; la marquer comme inconnue.
