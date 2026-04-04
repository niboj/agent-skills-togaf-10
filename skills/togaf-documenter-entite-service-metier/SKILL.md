---
name: togaf-documenter-entite-service-metier
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de service metier TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de processus si la demande porte surtout sur l execution interne.
---

# Skill : documenter l entite Service metier

## But

Produire une fiche d architecture TOGAF complete pour l entite **Service metier**.

## Quand utiliser

- Quand il faut documenter un service metier dans une cartographie TOGAF.
- Quand l utilisateur veut le relier a des acteurs, processus, contrats, qualites de service, donnees ou services d application.
- Quand une fiche doit distinguer le service metier de la fonction, du processus ou du composant qui le supporte.

## Entrees attendues

- Une source minimale sur le service metier: nom, description ou finalite.
- Si disponible, les informations de standardisation, les dates de revue, les acteurs, contrats ou processus associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles, en priorite la classe de standard et les dates de creation, revue ou retrait quand l information existe.
4. Documenter uniquement les relations justifiees avec les acteurs, contrats, qualites de service, processus, entites de donnees, services d application, unites organisationnelles ou composants technologiques logiques.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `04-services/services-metier/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le service metier est distinct d une fonction, d un processus ou d un contrat.
- Les attributs specifiques ne sont pas inventes sans source.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche permet de comprendre la gouvernance, les consommateurs et la realisation du service.

## Sortie attendue

- Une fiche Markdown complete pour un Service metier TOGAF.
- Un contenu exploitable dans la cartographie de services et d organisation.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une capacite, une fonction ou un service applicatif, expliciter la distinction.
- Si les dates de standardisation ou de revue ne sont pas connues, les laisser explicitement inconnues.
