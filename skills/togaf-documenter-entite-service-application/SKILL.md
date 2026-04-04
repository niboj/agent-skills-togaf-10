---
name: togaf-documenter-entite-service-application
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de service d application TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de composant applicatif si la demande porte sur la brique plutot que sur le service rendu.
---

# Skill : documenter l entite Service d application

## But

Produire une fiche d architecture TOGAF complete pour l entite **Service d application**.

## Quand utiliser

- Quand il faut documenter un service d application dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a des services metier, services technologiques, composants applicatifs logiques ou entites de donnees.
- Quand une fiche doit distinguer le service d application du composant qui le realise.

## Entrees attendues

- Une source minimale sur le service d application: nom, description ou finalite.
- Si disponible, les services metier automatisees, composants applicatifs logiques, services technologiques ou donnees associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les services metier, composants applicatifs logiques, services technologiques et entites de donnees.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `04-services/services-application/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le service d application est distinct d un composant applicatif logique ou physique.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche permet de comprendre ce que le service automatise ou expose.
- La tracabilite renvoie aux artefacts applicatifs connus.

## Sortie attendue

- Une fiche Markdown complete pour un Service d application TOGAF.
- Un contenu exploitable dans la cartographie applicative et de services.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une application complete ou un composant, expliciter la distinction.
- Si les donnees ou services relies ne sont pas confirmes, les noter comme hypotheses.
