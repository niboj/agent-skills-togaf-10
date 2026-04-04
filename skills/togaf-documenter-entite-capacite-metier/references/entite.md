# Référence d'entité : Capacité métier

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Aucun attribut additionnel (attributs de base uniquement)

## Relations sortantes (source -> cible)
- Capacité métier --Enables--> Chaîne de valeur
- Capacité métier --Is delivered by--> Fonction
- Capacité métier --Is influenced by--> Cours d'action
- Capacité métier --Is operationalized by--> Processus
- Capacité métier --Is used by--> Unité organisationnelle

## Relations entrantes (source -> cible)
- Cours d'action --Influences--> Capacité métier
- Fonction --Delivers--> Capacité métier
- Unité organisationnelle --Delivers--> Capacité métier
- Processus --Operationalizes--> Capacité métier
- Chaîne de valeur --Is enabled by--> Capacité métier

## Emplacement de dépôt recommandé
- `02-capacites-et-valeur/capacites-metier/`

## Gabarit de fiche
```md
# Capacité métier - <Nom>

## 1. Identité
- ID:
- Nom:
- Description:
- Catégorie:
- Source:
- Propriétaire:

## 2. Attributs spécifiques
- ...

## 3. Relations sortantes
- ...

## 4. Relations entrantes
- ...

## 5. Traçabilité
- Décisions liées:
- Exigences liées:
- Références TOGAF:
```

## Sources documentaires de reference
- `documentation/togaf_standard_architecture_content-clean-consolidated/02-2-togaf-content-framework-and-enterprise-metamodel.md` pour le vocabulaire de l entite, ses attributs et les relations du metamodel.
- `documentation/togaf_standard_architecture_content-clean-consolidated/03-3-architectural-artifacts.md` pour les catalogues, matrices, diagrammes et artefacts TOGAF ou l entite apparait.
- `documentation/togaf_standard_architecture_development_method-clean-consolidated/04-4-phase-b-business-architecture.md` pour le contexte ADM principal ou l entite est typiquement analysee ou detaillee.

## Regle de transition documentaire
- `documentation/` est la source de verite du depot pour TOGAF.
- Les anciens chemins `doc/` et `docs/` ne doivent plus etre cites dans les skills TOGAF de ce depot.

