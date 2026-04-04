---
name: togaf-documenter-entite-service-technologique
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de service technologique TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de composant technologique si la demande porte sur l infrastructure plutot que sur le service rendu.
---

# Skill : documenter l entite Service technologique

## But

Produire une fiche d architecture TOGAF complete pour l entite **Service technologique**.

## Quand utiliser

- Quand il faut documenter un service technologique dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a des composants technologiques logiques ou a des services d application.
- Quand une fiche doit distinguer le service technologique du composant qui le fournit.

## Entrees attendues

- Une source minimale sur le service technologique: nom, description ou finalite.
- Si disponible, la categorie de taxonomie, les composants technologiques logiques ou les services d application associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter l attribut specifique de categorie lorsque l information existe.
4. Documenter les relations justifiees avec les composants technologiques logiques et les services d application.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `04-services/services-technologiques/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le service technologique est distinct d un composant technologique.
- Les attributs specifiques ne sont pas inventes sans source.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche permet de comprendre quel service est fourni et a qui il sert.

## Sortie attendue

- Une fiche Markdown complete pour un Service technologique TOGAF.
- Un contenu exploitable dans la cartographie technique et de services.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une plateforme ou un composant, expliciter la distinction.
- Si la taxonomie ou la categorie ne sont pas connues, le signaler explicitement.
