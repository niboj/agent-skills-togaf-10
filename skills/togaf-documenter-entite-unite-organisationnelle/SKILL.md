---
name: togaf-documenter-entite-unite-organisationnelle
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d unite organisationnelle TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d acteur ou de localisation.
---

# Skill : documenter l entite Unite organisationnelle

## But

Produire une fiche d architecture TOGAF complete pour l entite **Unite organisationnelle**.

## Quand utiliser

- Quand il faut documenter une unite organisationnelle dans une cartographie TOGAF.
- Quand l utilisateur veut la relier a des acteurs, capacites metier, produits, fonctions, cours d action ou services metier.
- Quand une fiche doit distinguer l unite organisationnelle des roles ou acteurs qu elle contient.

## Entrees attendues

- Une source minimale sur l unite organisationnelle: nom, description ou perimetre.
- Si disponible, les acteurs, fonctions, services, produits ou decompositions organisationnelles associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les acteurs, capacites metier, produits, fonctions, services metier, cours d action, moteurs et unites organisationnelles parentes ou enfants.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/unites-organisationnelles/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L unite organisationnelle est distincte d un acteur, d un role ou d une localisation.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche permet de comprendre ce que l unite contient, delivre, gouverne ou supporte.
- La tracabilite renvoie aux artefacts organisationnels connus.

## Sortie attendue

- Une fiche Markdown complete pour une Unite organisationnelle TOGAF.
- Un contenu exploitable dans la cartographie organisationnelle et de gouvernance.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un service, une equipe projet ou un role, expliciter la distinction.
- Si la decomposition organisationnelle est incertaine, conserver les hypotheses comme telles.
