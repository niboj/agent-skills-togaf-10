---
name: togaf-documenter-entite-but
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de but TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d objectif, de principe ou de moteur.
---

# Skill : documenter l entite But

## But

Produire une fiche d architecture TOGAF complete pour l entite **But**.

## Quand utiliser

- Quand il faut formaliser un but strategique dans une cartographie TOGAF.
- Quand l utilisateur veut distinguer un but d un objectif, d un moteur ou d un cours d action.
- Quand une fiche doit rendre explicites les liens de decomposition, de realisation ou de specification du but.

## Entrees attendues

- Une source minimale sur le but: nom, description ou contexte strategique.
- Si disponible, les objectifs, moteurs ou cours d action relies.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Rassembler les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier si des attributs specifiques existent dans la source. Si aucun attribut additionnel n est etabli, le signaler explicitement.
4. Documenter uniquement les relations justifiees par la source, notamment avec les moteurs, objectifs, cours d action et buts parents ou enfants.
5. Structurer la fiche selon le gabarit de reference avec les sections Identite, Attributs specifiques, Relations sortantes, Relations entrantes et Tracabilite.
6. Preparer le livrable pour depot dans `01-strategie/objectifs-strategiques/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Les attributs de base sont complets ou marques comme inconnus.
- Le but n est pas confondu avec un objectif operatoire.
- Les relations retenues restent coherentes avec `references/entite.md`.
- La tracabilite mentionne les decisions, exigences ou references TOGAF connues.

## Sortie attendue

- Une fiche Markdown complete pour un But TOGAF.
- Un contenu directement exploitable dans la cartographie strategique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source hesite entre But et Objectif, expliciter le choix de modelisation retenu.
- Si le but reste trop abstrait ou insuffisamment documente, signaler les informations manquantes au lieu de les inventer.
