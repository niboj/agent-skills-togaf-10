---
name: togaf-documenter-entite-composant-technologique-physique
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de composant technologique physique TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche technologique logique si la demande porte sur une capacite technique abstraite.
---

# Skill : documenter l entite Composant technologique physique

## But

Produire une fiche d architecture TOGAF complete pour l entite **Composant technologique physique**.

## Quand utiliser

- Quand il faut documenter un composant technologique physique ou deploye.
- Quand l utilisateur veut le relier a un composant technologique logique, a des composants applicatifs physiques ou a d autres composants techniques.
- Quand une fiche doit etre exploitable dans une cartographie d infrastructure ou de plateforme.

## Entrees attendues

- Une source minimale sur le composant technologique physique: nom, description ou contexte de deploiement.
- Si disponible, les composants logiques, applicatifs ou techniques associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les composants technologiques logiques, composants applicatifs physiques et dependances techniques.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `07-technologie/composants-physiques-technologie/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le composant physique est distinct du composant technologique logique.
- Les relations retenues restent conformes a `references/entite.md`.
- La fiche permet de comprendre la realisation technique et les dependances d infrastructure.
- La tracabilite cite les decisions, environnements ou standards techniques connus.

## Sortie attendue

- Une fiche Markdown complete pour un Composant technologique physique TOGAF.
- Une vue exploitable dans la cartographie technologique physique.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit un service, une capacite ou un composant logique, expliciter la distinction.
- Si les dependances techniques restent incertaines, les formuler comme hypotheses.
