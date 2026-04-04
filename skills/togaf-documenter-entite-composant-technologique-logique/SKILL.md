---
name: togaf-documenter-entite-composant-technologique-logique
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant technologique logique TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche technologique physique si la demande porte sur un equipement ou un deploiement concret.
---

# Skill : documenter l entite Composant technologique logique

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant technologique logique**.

## Quand utiliser

- Quand il faut documenter un composant technologique logique dans l architecture cible ou existante.
- Quand l utilisateur veut le relier a des services metier, services technologiques ou composants technologiques physiques.
- Quand une fiche doit rester au niveau logique et non au niveau d installation.

## Entrees attendues

- Une source minimale sur le composant technologique logique: nom, description ou responsabilite.
- Si disponible, les services, composants physiques ou dependances associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les composants technologiques physiques, services metier, services technologiques ou autres composants logiques.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `07-technologie/composants-logiques-technologie/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant technologique logique reste distinct d un composant physique ou d un service.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche permet de comprendre le role de plateforme ou de dependance logique.
- La tracabilite cite les decisions ou standards techniques connus.

## Sortie attendue

- Une fiche Markdown complete pour un Composant technologique logique TOGAF.
- Une vue exploitable dans la cartographie technologique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit une technologie installee ou un composant physique, expliciter le niveau de modelisation retenu.
- Si plusieurs dependances techniques existent sans preuve claire, les conserver comme hypotheses.
