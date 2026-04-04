---
name: togaf-documenter-entite-fonction
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de fonction TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de processus si la demande porte sur une sequence d activites.
---

# Skill : documenter l entite Fonction

## But

Produire une fiche d architecture TOGAF complete pour l entite **Fonction**.

## Quand utiliser

- Quand il faut documenter une fonction organisationnelle ou metier dans une cartographie TOGAF.
- Quand l utilisateur veut la relier a des processus, services metier, acteurs, unites organisationnelles ou capacites metier.
- Quand une fiche doit distinguer la fonction de ce qui l execute ou de ce qu elle delivre.

## Entrees attendues

- Une source minimale sur la fonction: nom, description ou finalite.
- Si disponible, les processus, services, unites organisationnelles ou capacites associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les processus, services metier, acteurs, unites organisationnelles et capacites metier.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/fonctions/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La fonction est distincte d un processus ou d un service metier.
- Les relations sont conformes a `references/entite.md`.
- La fiche permet de comprendre ce que la fonction delivre, supporte ou decompose.
- La tracabilite renvoie aux decisions ou modeles organisationnels connus.

## Sortie attendue

- Une fiche Markdown complete pour une Fonction TOGAF.
- Un contenu exploitable dans la cartographie organisationnelle.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un processus, un role ou un service, expliciter la distinction.
- Si les dependances organisationnelles sont incertaines, les conserver comme hypotheses.
