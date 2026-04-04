---
name: togaf-documenter-entite-produit
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de produit TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de service si la demande porte sur une capacite fournie plutot que sur un livrable.
---

# Skill : documenter l entite Produit

## But

Produire une fiche d architecture TOGAF complete pour l entite **Produit**.

## Quand utiliser

- Quand l utilisateur veut formaliser un produit dans une cartographie TOGAF.
- Quand il faut distinguer clairement ce qui est delivre comme produit par un processus, une unite organisationnelle ou un cours d action.
- Quand une fiche produit doit etre normalisee avant depot dans la structure cible.

## Entrees attendues

- Une description du produit ou une source qui le mentionne.
- Si disponible, les processus, unites organisationnelles ou cours d action associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer l identite du produit avec `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier s il existe des attributs specifiques utiles dans la source. Si aucun attribut additionnel n est etabli, le signaler explicitement au lieu d inventer du contenu.
4. Documenter les relations sortantes du produit vers les entites qui le produisent, seulement quand la source permet de les justifier.
5. Documenter les relations entrantes depuis les cours d action, unites organisationnelles et processus qui influencent ou delivrent le produit.
6. Rediger la tracabilite et preparer le depot cible dans `02-capacites-et-valeur/produits/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Les attributs de base sont complets ou marques comme inconnus.
- Les relations sont limitees a celles reconnues dans `references/entite.md`.
- Le produit n est pas confondu avec un service, une capacite ou un livrable de projet.
- La fiche reste concise et centree sur le produit comme resultat delivre.

## Sortie attendue

- Une fiche Markdown exploitable pour l entite Produit.
- Des relations entrantes et sortantes suffisamment explicites pour la cartographie.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source melange produit et service, expliciter la decision de modelisation retenue.
- Si plusieurs producteurs existent sans preuve claire, lister les hypotheses au lieu de figer une relation incertaine.
