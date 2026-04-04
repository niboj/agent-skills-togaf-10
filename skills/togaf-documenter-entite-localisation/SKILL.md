---
name: togaf-documenter-entite-localisation
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de localisation TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d unite organisationnelle si la demande porte sur une structure plutot que sur un lieu.
---

# Skill : documenter l entite Localisation

## But

Produire une fiche d architecture TOGAF complete pour l entite **Localisation**.

## Quand utiliser

- Quand il faut documenter une localisation dans une cartographie TOGAF.
- Quand une fiche doit distinguer le lieu de l unite organisationnelle, du composant ou de l acteur qui y est rattache.
- Quand il faut formaliser la categorie de localisation pour soutenir l architecture d entreprise.

## Entrees attendues

- Une source minimale sur la localisation: nom, description ou contexte.
- Si disponible, la categorie de lieu, la region, le pays, le site ou le batiment associe.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter l attribut specifique de categorie de localisation lorsque l information existe.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/localisations/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La localisation est decrite comme un lieu et non comme une unite organisationnelle.
- Les attributs specifiques restent factuels et non interpretes.
- Aucune relation n est inventee sans reference explicite.
- La tracabilite permet de retrouver la source descriptive ou administrative.

## Sortie attendue

- Une fiche Markdown complete pour une Localisation TOGAF.
- Un contenu exploitable dans les travaux organisationnels et de deploiement.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une unite organisationnelle ou un site technique, expliciter la distinction.
- Si la categorie de localisation n est pas connue, la signaler comme information manquante.
