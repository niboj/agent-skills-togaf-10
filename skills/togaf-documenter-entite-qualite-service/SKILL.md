---
name: togaf-documenter-entite-qualite-service
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de qualite de service TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de contrat ou de service seule.
---

# Skill : documenter l entite Qualite de service

## But

Produire une fiche d architecture TOGAF complete pour l entite **Qualite de service**.

## Quand utiliser

- Quand il faut documenter une qualite de service dans une cartographie TOGAF.
- Quand l utilisateur veut la relier a un contrat de service.
- Quand une fiche doit distinguer la qualite de service d un contrat ou d un indicateur de mesure.

## Entrees attendues

- Une source minimale sur la qualite de service: nom, description ou engagement.
- Si disponible, les contrats ou services concernes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Signaler explicitement si aucun attribut specifique additionnel n est etabli dans la source.
4. Documenter les relations justifiees avec les contrats de service.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `04-services/qualite-de-service/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La qualite de service est decrite comme une attente ou caracteristique de service.
- Les relations retenues sont conformes a `references/entite.md`.
- La fiche ne confond pas qualite de service, contrat et mesure.
- La tracabilite renvoie aux engagements ou artefacts de gouvernance connus.

## Sortie attendue

- Une fiche Markdown complete pour une Qualite de service TOGAF.
- Un contenu exploitable pour la gouvernance de services.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot un indicateur ou un SLA detaille, expliciter la distinction.
- Si le contrat associe n est pas connu, le signaler comme information manquante.
