---
name: togaf-documenter-entite-exigence
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d exigence TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de contrainte ou d hypothese si la demande ne porte pas sur un besoin formel.
---

# Skill : documenter l entite Exigence

## But

Produire une fiche d architecture TOGAF complete pour l entite **Exigence**.

## Quand utiliser

- Quand il faut formaliser une exigence d architecture, de conformite ou de solution.
- Quand l utilisateur veut documenter l enonce, la rationale et les criteres d acceptation d une exigence.
- Quand une fiche doit distinguer clairement une exigence d une contrainte ou d une hypothese.

## Entrees attendues

- Une source minimale sur l exigence: nom, description ou contexte.
- Si disponible, l enonce normatif, la rationale et les criteres d acceptation.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles a l exigence, en priorite l enonce `shall/should/may`, la rationale et les criteres d acceptation.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/exigences/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L exigence est formulee de facon testable et non ambigue.
- Les attributs specifiques ne sont pas laisses vagues si la source permet de les preciser.
- La fiche ne confond pas exigence, contrainte et principe.
- La tracabilite permet de retrouver le besoin ou la decision d origine.

## Sortie attendue

- Une fiche Markdown complete pour une Exigence TOGAF.
- Un contenu exploitable dans les travaux de gouvernance, de conception et de validation.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source ne contient pas de formulation normative claire, le signaler explicitement.
- Si les criteres d acceptation sont absents, ne pas les inventer; noter le manque.
