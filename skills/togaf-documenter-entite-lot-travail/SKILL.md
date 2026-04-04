---
name: togaf-documenter-entite-lot-travail
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de lot de travail TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de projet complete ou un simple cours d action.
---

# Skill : documenter l entite Lot de travail

## But

Produire une fiche d architecture TOGAF complete pour l entite **Lot de travail**.

## Quand utiliser

- Quand il faut documenter un lot de travail, un work stream, un projet ou un programme dans une trajectoire TOGAF.
- Quand l utilisateur veut expliciter la capacite livree par ce lot de travail.
- Quand une fiche doit distinguer le lot de travail d un cours d action ou d une capacite.

## Entrees attendues

- Une source minimale sur le lot de travail: nom, description ou contexte de transformation.
- Si disponible, la categorie du lot et la capacite livree.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles, en priorite la categorie et la capacite livree quand l information existe.
4. Documenter les relations justifiees avec les capacites livrees.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/lots-de-travail/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le lot de travail est decrit comme un element de transformation et non comme une capacite.
- Les attributs specifiques ne sont pas inventes sans source.
- Les relations retenues correspondent a `references/entite.md`.
- La tracabilite renvoie aux artefacts de planification ou de portefeuille connus.

## Sortie attendue

- Une fiche Markdown complete pour un Lot de travail TOGAF.
- Un contenu exploitable dans les travaux de transformation et de feuille de route.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un cours d action ou un projet de livraison sans capacite claire, expliciter la distinction.
- Si la capacite livree n est pas connue, la signaler comme information manquante.
