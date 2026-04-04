---
name: togaf-documenter-entite-contrainte
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de contrainte TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d exigence si la demande porte sur un besoin a satisfaire.
---

# Skill : documenter l entite Contrainte

## But

Produire une fiche d architecture TOGAF complete pour l entite **Contrainte**.

## Quand utiliser

- Quand il faut formaliser une contrainte d architecture, de gouvernance ou de conformite.
- Quand une fiche doit rendre visible une contrainte sans la confondre avec une exigence ou un principe.
- Quand il faut deposer cette information dans une structure TOGAF traçable.

## Entrees attendues

- Une source minimale sur la contrainte: nom, description ou contexte.
- Si disponible, les decisions, exigences ou politiques auxquelles elle se rattache.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier si des attributs specifiques existent dans la source. Si ce n est pas le cas, conserver uniquement les attributs de base.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference et completer la tracabilite.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/contraintes/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La contrainte est formulee de facon claire et testable.
- La fiche ne confond pas contrainte, exigence et principe.
- Aucune relation n est inventee en l absence de reference explicite.
- La tracabilite permet de retrouver la source de la contrainte.

## Sortie attendue

- Une fiche Markdown complete pour une Contrainte TOGAF.
- Un contenu exploitable dans les travaux de gouvernance et de conformite.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source ressemble davantage a une exigence formelle, signaler l ambiguite avant finalisation.
- Si la contrainte n a pas de portee claire, documenter cette limite explicitement.
