---
name: togaf-documenter-entite-acteur
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche d acteur TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de role ou d unite organisationnelle.
---

# Skill : documenter l entite Acteur

## But

Produire une fiche d architecture TOGAF complete pour l entite **Acteur**.

## Quand utiliser

- Quand l utilisateur veut documenter un acteur TOGAF a partir d informations textuelles, d un atelier ou d un artefact existant.
- Quand il faut normaliser une fiche d acteur pour la rendre traçable, comparable et deposable dans la structure cible.
- Quand il faut expliciter les relations de l acteur avec les unites organisationnelles, processus, roles, fonctions, services metier, evenements et entites de donnees.

## Entrees attendues

- Une source minimale sur l acteur: nom, description ou contexte.
- Si disponible, les informations sur ses objectifs, taches et rattachement organisationnel.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Rassembler les attributs minimaux: `ID`, `Nom`, `Description`, `Categorie`, `Source`, `Proprietaire`.
3. Ajouter les attributs specifiques utiles a l entite Acteur, en priorite `Nombre ETP`, `Objectifs de l acteur` et `Taches de l acteur` quand l information existe.
4. Documenter les relations sortantes et entrantes en privilegiant uniquement celles qui sont justifiees par la source. Ne pas inventer de relation absente.
5. Structurer la fiche selon le gabarit de reference avec les sections Identite, Attributs specifiques, Relations sortantes, Relations entrantes et Tracabilite.
6. Indiquer le chemin de depot recommande `03-organisation/acteurs/` ou signaler explicitement si un autre emplacement est impose par le contexte.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Tous les attributs de base sont renseignes ou explicitement marques comme inconnus.
- Les relations sont coherentes avec la liste de `references/entite.md`.
- Les attributs specifiques ne dupliquent pas les attributs de base.
- La tracabilite cite au moins les decisions, exigences ou references TOGAF pertinentes quand elles sont connues.

## Sortie attendue

- Une fiche Markdown complete pour un Acteur TOGAF.
- Un contenu suffisamment precis pour etre relu sans consulter la source brute.
- Un livrable directement deposable dans la structure d architecture cible.

## Cas limites

- Si la source ne permet pas de distinguer Acteur et Role, signaler l ambiguite avant de finaliser la fiche.
- Si les objectifs ou taches de l acteur sont inconnus, ne pas les inventer; laisser une mention explicite d information manquante.
