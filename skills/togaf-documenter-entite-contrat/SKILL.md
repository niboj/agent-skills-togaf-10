---
name: togaf-documenter-entite-contrat
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de contrat TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de service ou de qualite de service seule.
---

# Skill : documenter l entite Contrat

## But

Produire une fiche d architecture TOGAF complete pour l entite **Contrat**.

## Quand utiliser

- Quand il faut documenter un contrat de service dans une cartographie TOGAF.
- Quand l utilisateur veut expliciter les engagements comportementaux et les liens avec un service metier ou une qualite de service.
- Quand une fiche doit rester centree sur la gouvernance du service.

## Entrees attendues

- Une source minimale sur le contrat: nom, description ou contexte de service.
- Si disponible, les services appeles, appelants, caracteristiques comportementales et qualites de service associees.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Ajouter les attributs specifiques utiles au contrat, en priorite les caracteristiques comportementales, le service appelant et le service appele quand l information existe.
4. Documenter uniquement les relations justifiees avec les services metier et la qualite de service.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `04-services/contrats-de-service/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- Le contrat est distinct d un service metier ou d une qualite de service.
- Les attributs specifiques ne sont pas inventes sans source.
- Les relations retenues correspondent a `references/entite.md`.
- La fiche permet de comprendre les engagements de gouvernance et de mesure.

## Sortie attendue

- Une fiche Markdown complete pour un Contrat TOGAF.
- Un contenu exploitable pour la gouvernance de services.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une politique ou une entente informelle, expliciter la nature du document.
- Si les services lies ne sont pas clairement identifies, conserver cette incertitude dans la fiche.
