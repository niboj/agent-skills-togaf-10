# Référence d'entité : Fonction

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Aucun attribut additionnel explicite dans la table; utiliser les attributs de base TOGAF.

## Relations sortantes (source -> cible)
- Fonction --Communicates with--> Fonction
- Fonction --Decomposes--> Fonction
- Fonction --Decomposes--> Processus
- Fonction --Delivers--> Capacité métier
- Fonction --Is bounded by--> Service métier
- Fonction --Is influenced by--> Cours d'action
- Fonction --Is owned by--> Unité organisationnelle
- Fonction --Orchestrates--> Processus
- Fonction --Supports--> Acteur

## Relations entrantes (source -> cible)
- Acteur --Interacts with--> Fonction
- Acteur --Performs--> Fonction
- Capacité métier --Is delivered by--> Fonction
- Service métier --Provides governed interface to access--> Fonction
- Cours d'action --Influences--> Fonction
- Fonction --Communicates with--> Fonction
- Fonction --Decomposes--> Fonction
- Unité organisationnelle --Enables--> Fonction
- Processus --Is realized by--> Fonction
- Processus --Supports--> Fonction

## Emplacement de dépôt recommandé
- `03-organisation/fonctions/`

## Gabarit de fiche
```md
# Fonction - <Nom>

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

