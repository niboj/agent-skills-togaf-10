---
name: togaf-documenter-entite-mesure
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de mesure TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d objectif si la demande porte sur la cible plutot que sur la mesure.
---

# Skill : documenter l entite Mesure

## But

Produire une fiche d architecture TOGAF complete pour l entite **Mesure**.

## Quand utiliser

- Quand il faut documenter une mesure de suivi strategique ou operationnel.
- Quand l utilisateur veut la relier a un objectif ou a une decomposition de mesures.
- Quand une fiche doit distinguer clairement une mesure d un objectif ou d une qualite de service.

## Entrees attendues

- Une source minimale sur la mesure: nom, description ou indicateur.
- Si disponible, les objectifs relies, la decomposition ou les criteres de performance.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les objectifs ou autres mesures.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `01-strategie/mesures/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La mesure est formulee comme un indicateur ou critere observable.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche ne confond pas mesure, objectif et exigence.
- La tracabilite permet de retrouver le cadre de suivi ou de gouvernance.

## Sortie attendue

- Une fiche Markdown complete pour une Mesure TOGAF.
- Un contenu exploitable dans la cartographie strategique et le pilotage.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un objectif ou une cible numerique sans contexte, expliciter la distinction.
- Si les criteres de performance sont incomplets, le signaler explicitement.
