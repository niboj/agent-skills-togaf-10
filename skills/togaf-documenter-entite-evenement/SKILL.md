---
name: togaf-documenter-entite-evenement
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d evenement TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de processus si la demande porte surtout sur l enchainement d activites.
---

# Skill : documenter l entite Evenement

## But

Produire une fiche d architecture TOGAF complete pour l entite **Evenement**.

## Quand utiliser

- Quand il faut documenter un evenement declencheur ou resolu dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a des acteurs, processus ou services metier.
- Quand une fiche doit distinguer l evenement de l activite ou du processus qui le traite.

## Entrees attendues

- Une source minimale sur l evenement: nom, description ou contexte.
- Si disponible, les acteurs, processus ou services metier qui le generent ou le resolvent.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les acteurs, processus et services metier qui generent ou resolvent l evenement.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/evenements/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- L evenement est decrit comme un fait ou un declencheur, pas comme une activite.
- Les relations sont conformes a `references/entite.md`.
- La fiche permet de comprendre qui genere et qui resout l evenement.
- La tracabilite renvoie aux processus ou decisions connus.

## Sortie attendue

- Une fiche Markdown complete pour un Evenement TOGAF.
- Un contenu exploitable dans la cartographie organisationnelle et de services.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une etape de processus ou une alerte technique, expliciter la distinction.
- Si le generateur ou le resolvant n est pas connu, l indiquer comme information manquante.
