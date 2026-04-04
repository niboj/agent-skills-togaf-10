---
name: togaf-documenter-entite-role
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de role TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d acteur si la demande porte sur une personne, un groupe ou un participant.
---

# Skill : documenter l entite Role

## But

Produire une fiche d architecture TOGAF complete pour l entite **Role**.

## Quand utiliser

- Quand il faut documenter un role dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a des acteurs, processus ou autres roles.
- Quand une fiche doit distinguer clairement le role de l acteur qui l execute.

## Entrees attendues

- Une source minimale sur le role: nom, description ou responsabilite.
- Si disponible, les acteurs, processus ou decompositions de role associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les acteurs, processus et roles parents ou enfants.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/roles/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le role est distinct d un acteur ou d une unite organisationnelle.
- Les relations retenues restent conformes a `references/entite.md`.
- La fiche permet de comprendre qui porte le role et dans quels processus il intervient.
- La tracabilite renvoie aux artefacts organisationnels connus.

## Sortie attendue

- Une fiche Markdown complete pour un Role TOGAF.
- Un contenu exploitable dans la cartographie organisationnelle.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une personne, un poste ou un acteur, expliciter la distinction.
- Si plusieurs acteurs executent le role sans clarification, conserver cette incertitude comme telle.
