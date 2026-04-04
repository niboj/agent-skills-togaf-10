---
name: togaf-documenter-entite-composant-applicatif-logique
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant applicatif logique TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de composant applicatif physique si la demande porte sur une instance ou un deploiement.
---

# Skill : documenter l entite Composant applicatif logique

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant applicatif logique**.

## Quand utiliser

- Quand il faut documenter un composant applicatif logique dans une architecture cible ou existante.
- Quand l utilisateur veut expliciter ses relations avec les services d application, composants physiques ou composants logiques de donnees.
- Quand une fiche doit rester au niveau logique sans deriver vers l infrastructure.

## Entrees attendues

- Une source minimale sur le composant: nom, description ou responsabilite logique.
- Si disponible, les services d application, composants physiques ou dependances logiques associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier si des attributs specifiques existent. Si aucun attribut additionnel n est prevu, le signaler explicitement.
4. Documenter uniquement les relations justifiees par la source, en priorite avec les services d application, composants applicatifs physiques, composants technologiques logiques et composants logiques de donnees.
5. Structurer la fiche selon le gabarit de reference et completer la tracabilite.
6. Preparer le livrable pour depot dans `06-applications/composants-logiques/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant logique reste distinct du composant physique.
- Les relations retenues correspondent a `references/entite.md`.
- La fiche explique clairement le role logique du composant.
- La tracabilite cite les decisions ou references d architecture connues.

## Sortie attendue

- Une fiche Markdown complete pour un Composant applicatif logique TOGAF.
- Un contenu directement exploitable dans la cartographie applicative.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source melange logique et physique, expliciter le niveau de modelisation retenu.
- Si les dependances applicatives sont incertaines, les noter comme hypotheses plutot que comme faits.
