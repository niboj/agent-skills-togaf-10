---
name: togaf-documenter-entite-information-metier
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d information metier TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d entite de donnees si la demande porte sur une donnee stable et structuree.
---

# Skill : documenter l entite Information metier

## But

Produire une fiche d architecture TOGAF complete pour l entite **Information metier**.

## Quand utiliser

- Quand il faut documenter une information metier dans une cartographie TOGAF.
- Quand une fiche doit distinguer cette information des entites de donnees ou des composants de donnees.
- Quand il faut rendre explicite la signification metier d une information sans entrer dans le detail technique.

## Entrees attendues

- Une source minimale sur l information metier: nom, description ou usage.
- Si disponible, les processus, services ou objets metier relies.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference et completer la tracabilite.
6. Preparer le livrable pour depot dans `05-information-donnees/information-metier/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L information metier est formulee au bon niveau d abstraction.
- La fiche ne confond pas information metier, entite de donnees et composant de donnees.
- Aucune relation n est inventee sans reference explicite.
- La tracabilite permet de retrouver la source ou le contexte metier.

## Sortie attendue

- Une fiche Markdown complete pour une Information metier TOGAF.
- Un contenu exploitable dans les travaux de cartographie de l information.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une donnee technique ou une entite de donnees, expliciter la distinction.
- Si le contexte d usage n est pas connu, le mentionner comme information manquante.
