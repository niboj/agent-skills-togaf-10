---
name: togaf-documenter-entite-composant-physique-donnees
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant physique de donnees TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche logique si la demande ne porte pas sur l hebergement ou l implementation.
---

# Skill : documenter l entite Composant physique de donnees

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant physique de donnees**.

## Quand utiliser

- Quand il faut documenter l implementation physique d un composant de donnees.
- Quand l utilisateur veut relier ce composant a son equivalent logique ou aux composants applicatifs physiques qui l utilisent.
- Quand une fiche doit etre exploitable dans une cartographie physique de l information.

## Entrees attendues

- Une source minimale sur le composant physique de donnees: nom, description ou environnement d hebergement.
- Si disponible, les composants logiques de donnees ou composants applicatifs physiques associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les composants logiques de donnees, composants applicatifs physiques et autres composants physiques de donnees.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `05-information-donnees/composants-physiques-donnees/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant physique est distinct du composant logique de donnees.
- Les relations retenues restent conformes a `references/entite.md`.
- La fiche permet de comprendre la realisation physique et les usages applicatifs.
- La tracabilite cite les decisions ou inventaires connus.

## Sortie attendue

- Une fiche Markdown complete pour un Composant physique de donnees TOGAF.
- Une vue exploitable pour l architecture de donnees physique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une base de donnees, une technologie ou une entite de donnees, expliciter la distinction.
- Si les relations de realisation sont incertaines, les conserver comme hypotheses.
