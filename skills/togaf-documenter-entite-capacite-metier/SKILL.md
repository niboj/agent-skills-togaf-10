---
name: togaf-documenter-entite-capacite-metier
description: Utiliser ce skill quand il faut rediger, completer ou normaliser une fiche de capacite metier TOGAF en francais, surtout quand la demande parle de cartographie, modelisation, fiche d entite, relations TOGAF, attributs, tracabilite ou chemin de depot. Ne pas l utiliser pour une fiche de capacite generique ou de service metier si la demande porte surtout sur l offre.
---

# Skill : documenter l entite Capacite metier

## But

Produire une fiche d architecture TOGAF complete pour l entite **Capacite metier**.

## Quand utiliser

- Quand il faut documenter une capacite metier et ses dependances dans la cartographie TOGAF.
- Quand l utilisateur veut la relier a une chaine de valeur, un processus, une fonction, un cours d action ou une unite organisationnelle.
- Quand une fiche doit rester centree sur la capacite metier plutot que sur sa realisation technique.

## Entrees attendues

- Une source minimale sur la capacite metier: nom, description ou contexte.
- Si disponible, les fonctions, processus, cours d action ou chaines de valeur associes.
- Le fichier `references/entite.md` comme reference normative locale.
- Les fichiers cites dans la section `Sources documentaires de reference` de `references/entite.md`, sous `documentation/`, comme source TOGAF de verite.

## Procedure

1. Lire `references/entite.md` et les fichiers listes dans sa section `Sources documentaires de reference` pour confirmer les attributs, relations et artefacts TOGAF applicables a l entite.
2. Renseigner les attributs de base `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Verifier si la source apporte des attributs specifiques. Si ce n est pas le cas, conserver uniquement les attributs de base.
4. Documenter les relations entrantes et sortantes avec les chaines de valeur, fonctions, cours d action, processus et unites organisationnelles lorsque la source le justifie.
5. Structurer la fiche selon le gabarit de reference puis completer la tracabilite.
6. Preparer le livrable pour depot dans `02-capacites-et-valeur/capacites-metier/`.

## Controles qualite

- La tracabilite mentionne explicitement `references/entite.md` et au moins un fichier pertinent sous `documentation/`.
- La capacite metier est distincte d une capacite d entreprise.
- Les relations sont limitees a celles prevues dans `references/entite.md`.
- Aucun attribut specifique n est invente sans preuve dans la source.
- La fiche permet de comprendre ce qui active, livre ou operationalise la capacite metier.

## Sortie attendue

- Une fiche Markdown complete pour une Capacite metier TOGAF.
- Une vue relationnelle exploitable dans la cartographie de valeur et d organisation.
- Un livrable coherent avec le chemin de depot recommande.

## Cas limites

- Si la source decrit plutot une fonction ou un processus, signaler l ambiguite avant de finaliser.
- Si plusieurs unites organisationnelles ou fonctions sont mentionnees sans role clair, conserver les hypotheses explicites.
