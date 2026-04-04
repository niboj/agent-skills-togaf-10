---
name: togaf-documenter-entite-controle
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de controle TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de contrainte ou d exigence si la demande porte sur une obligation plutot que sur un controle.
---

# Skill : documenter l entite Controle

## But

Produire une fiche d architecture TOGAF complete pour l entite **Controle**.

## Quand utiliser

- Quand il faut formaliser un controle applique a un processus.
- Quand l utilisateur veut distinguer le controle d une contrainte, d une exigence ou d une qualite de service.
- Quand une fiche doit documenter le role du controle dans le bon fonctionnement d un processus.

## Entrees attendues

- Une source minimale sur le controle: nom, description ou contexte d application.
- Si disponible, les processus concernes et les artefacts de gouvernance relies.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les processus que le controle encadre.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/controles/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le controle est decrit comme un mecanisme de gouvernance et non comme une exigence.
- Les relations sont conformes a `references/entite.md`.
- La fiche permet de comprendre quel processus est encadre ou protege.
- La tracabilite permet de retrouver la source de gouvernance associee.

## Sortie attendue

- Une fiche Markdown complete pour un Controle TOGAF.
- Un contenu exploitable pour l architecture organisationnelle et la gouvernance.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit un principe ou une contrainte plutot qu un controle operationnel, expliciter l ambiguite.
- Si le processus cible n est pas connu, le signaler comme information manquante.
