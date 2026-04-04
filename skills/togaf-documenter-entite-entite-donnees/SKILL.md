---
name: togaf-documenter-entite-entite-donnees
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d entite de donnees TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de composant de donnees ou un attribut isole.
---

# Skill : documenter l entite Entite de donnees

## But

Produire une fiche d architecture TOGAF complete pour l entite **Entite de donnees**.

## Quand utiliser

- Quand il faut documenter une entite de donnees dans une architecture informationnelle.
- Quand l utilisateur veut la relier a des acteurs, services metier, composants logiques de donnees ou autres entites de donnees.
- Quand une fiche doit rester centree sur la donnee metier plutot que sur sa technologie d hebergement.

## Entrees attendues

- Une source minimale sur l entite de donnees: nom, description ou perimetre metier.
- Si disponible, les services, acteurs, composants logiques ou relations de decomposition associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les services metier, acteurs, composants logiques de donnees et autres entites de donnees.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `05-information-donnees/entites-de-donnees/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L entite de donnees reste distincte d un composant logique ou physique de donnees.
- Les relations retenues correspondent a `references/entite.md`.
- La fiche permet de comprendre la portee metier de la donnee.
- La tracabilite renvoie aux modeles ou decisions connus.

## Sortie attendue

- Une fiche Markdown complete pour une Entite de donnees TOGAF.
- Un contenu exploitable dans la cartographie de l information.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un attribut, un composant de donnees ou un objet technique, expliciter la distinction.
- Si les usages metier sont incomplets, les mentionner comme informations manquantes.
