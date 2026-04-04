---
name: togaf-documenter-entite-capacite
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de capacite TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de capacite metier ou de processus si la demande porte sur l execution.
---

# Skill : documenter l entite Capacite

## But

Produire une fiche d architecture TOGAF complete pour l entite **Capacite**.

## Quand utiliser

- Quand il faut documenter une capacite d entreprise dans une cartographie TOGAF.
- Quand il faut distinguer la capacite de ce qui la realise ou la livre, notamment les lots de travail.
- Quand une fiche doit expliciter la valeur d affaires ou les increments de maturite associes.

## Entrees attendues

- Une source minimale sur la capacite: nom, description ou contexte de transformation.
- Si disponible, les informations de valeur d affaires, maturite ou qualite.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer l identite avec `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles a la capacite, en priorite la valeur d affaires et les increments de maturite ou de qualite quand l information existe.
4. Documenter les relations uniquement si elles sont justifiees par la source, notamment avec les lots de travail qui livrent la capacite.
5. Structurer la fiche selon le gabarit de reference et completer la section de tracabilite.
6. Preparer le livrable pour depot dans `02-capacites-et-valeur/capacites-entreprise/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Les attributs de base sont complets ou explicitement inconnus.
- Les attributs specifiques n introduisent pas de metriques sans source.
- La capacite n est pas confondue avec une capacite metier ou un lot de travail.
- Les relations restent limitees a celles prevues dans `references/entite.md`.

## Sortie attendue

- Une fiche Markdown complete pour une Capacite TOGAF.
- Un contenu utile a la planification et a la lecture de la feuille de route.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source melange capacite et capacite metier, expliciter la distinction retenue.
- Si la valeur d affaires ou la maturite ne sont pas connues, le mentionner au lieu de les estimer.
