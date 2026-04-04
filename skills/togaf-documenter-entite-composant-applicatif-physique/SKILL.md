---
name: togaf-documenter-entite-composant-applicatif-physique
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant applicatif physique TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de composant applicatif logique si la demande porte sur une responsabilite abstraite.
---

# Skill : documenter l entite Composant applicatif physique

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant applicatif physique**.

## Quand utiliser

- Quand il faut documenter l implementation physique d un composant applicatif.
- Quand l utilisateur veut relier ce composant a son equivalent logique, a l infrastructure technologique ou aux composants physiques de donnees.
- Quand une fiche doit etre exploitable dans une cartographie de deploiement applicatif.

## Entrees attendues

- Une source minimale sur le composant physique: nom, description ou contexte de deploiement.
- Si disponible, les composants logiques, technologiques ou de donnees associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement s il n existe pas d attribut additionnel etabli dans la source.
4. Documenter les relations justifiees avec les composants applicatifs logiques, composants technologiques physiques et composants physiques de donnees.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `06-applications/composants-physiques/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant physique est distinct d un composant logique ou purement technologique.
- Les relations sont coherentes avec `references/entite.md`.
- La fiche permet de comprendre le role du composant dans le paysage applicatif deploye.
- La tracabilite reste suffisante pour rattacher la fiche aux decisions d architecture.

## Sortie attendue

- Une fiche Markdown complete pour un Composant applicatif physique TOGAF.
- Une vue exploitable dans la cartographie applicative physique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit un service ou une plateforme plutot qu un composant, signaler l ambiguite.
- Si les relations de realisation sont incertaines, les formuler comme hypotheses.
