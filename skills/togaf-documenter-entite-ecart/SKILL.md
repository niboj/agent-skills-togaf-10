---
name: togaf-documenter-entite-ecart
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d ecart TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche d exigence ou de lot de travail.
---

# Skill : documenter l entite Ecart

## But

Produire une fiche d architecture TOGAF complete pour l entite **Ecart**.

## Quand utiliser

- Quand il faut formaliser un ecart entre l etat actuel et l etat cible.
- Quand une fiche doit rendre visible un manque, un delai ou une divergence de capacite, de gouvernance ou de conception.
- Quand il faut garder une trace claire d un ecart sans le confondre avec une exigence ou une hypothese.

## Entrees attendues

- Une source minimale sur l ecart: nom, description ou contexte d analyse.
- Si disponible, les artefacts source et cible auxquels l ecart se rattache.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement s il n existe pas d attribut specifique additionnel dans la reference locale.
4. N ajouter aucune relation si elle n est pas explicitement prevue ou justifiee par la source.
5. Structurer la fiche selon le gabarit de reference et completer la tracabilite avec les artefacts compares.
6. Preparer le livrable pour depot dans `08-gouvernance-exigences/ecarts/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L ecart est formule de facon observable et non abstraite.
- La fiche ne confond pas ecart, exigence et hypothese.
- Aucune relation n est inventee sans reference explicite.
- La tracabilite permet de retrouver les artefacts de comparaison.

## Sortie attendue

- Une fiche Markdown complete pour un Ecart TOGAF.
- Un contenu exploitable dans les travaux de gouvernance et de transition.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source n exprime pas clairement l etat cible ou l etat actuel, le signaler explicitement.
- Si l ecart ressemble plutot a un risque ou a une hypothese, noter l ambiguite.
