---
name: togaf-documenter-entite-hypothese
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d hypothese TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de fait etabli ou d exigence.
---

# Skill : documenter l entite Hypothese

## But

Produire une fiche d architecture TOGAF complete pour l entite **Hypothese**.

## Quand utiliser

- Quand il faut formaliser une hypothese de travail ou de conception.
- Quand une fiche doit rendre visible une incertitude structurante sans la confondre avec une exigence, une contrainte ou un risque.
- Quand il faut deposer une hypothese dans une structure TOGAF traçable.

## Entrees attendues

- Une source minimale sur l hypothese: nom, description ou contexte.
- Si disponible, les artefacts, decisions ou scenarios auxquels elle se rattache.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference et completer la tracabilite avec les artefacts relies.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/hypotheses/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L hypothese est formulee comme une supposition a verifier et non comme un fait etabli.
- La fiche ne confond pas hypothese, exigence et contrainte.
- Aucune relation n est inventee sans reference explicite.
- La tracabilite permet de retrouver le contexte de l hypothese.

## Sortie attendue

- Une fiche Markdown complete pour une Hypothese TOGAF.
- Un contenu exploitable dans les travaux d exploration et de gouvernance.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un risque ou une exigence, signaler l ambiguite.
- Si l hypothese n a pas de conditions de verification connues, le mentionner explicitement.
