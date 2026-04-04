---
name: togaf-documenter-entite-composant-logique-donnees
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant logique de donnees TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d entite de donnees ou de composant physique de donnees.
---

# Skill : documenter l entite Composant logique de donnees

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant logique de donnees**.

## Quand utiliser

- Quand il faut documenter un composant logique de donnees dans une architecture informationnelle.
- Quand l utilisateur veut le relier aux entites de donnees, composants physiques de donnees ou composants applicatifs logiques.
- Quand une fiche doit rester au niveau logique et non au niveau d implementation physique.

## Entrees attendues

- Une source minimale sur le composant logique de donnees: nom, description ou perimetre de donnees.
- Si disponible, les entites de donnees encapsulees, composants physiques ou applications associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les entites de donnees, composants physiques de donnees et composants applicatifs logiques.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `05-information-donnees/composants-logiques-donnees/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant logique de donnees reste distinct du composant physique.
- Les relations retenues correspondent a `references/entite.md`.
- La fiche permet de comprendre l encapsulation et les usages applicatifs.
- La tracabilite permet de relier la fiche aux decisions ou modeles de donnees connus.

## Sortie attendue

- Une fiche Markdown complete pour un Composant logique de donnees TOGAF.
- Un contenu directement exploitable dans la cartographie de l information.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit une entite de donnees plutot qu un composant, expliciter la distinction.
- Si les relations applicatives sont supposees mais non prouvees, les conserver comme hypotheses.
