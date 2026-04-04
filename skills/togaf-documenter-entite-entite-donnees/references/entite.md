# Référence d'entité : Entité de données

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
- Entité de données --Decomposes--> Entité de données
- Entité de données --Is accessed and updated through--> Service métier
- Entité de données --Is supplied or consumed by--> Acteur
- Entité de données --Relates to--> Entité de données
- Entité de données --Resides within--> Composant logique de données
- Entité de données --Used by--> Service d'application

## Relations entrantes (source -> cible)
- Acteur --Supplies or consumes--> Entité de données
- Service d'application --Used by--> Entité de données
- Service métier --Is accessed and updated through--> Entité de données
- Entité de données --Decomposes--> Entité de données
- Entité de données --Relates to--> Entité de données
- Composant logique de données --Encapsulates--> Entité de données

## Emplacement de dépôt recommandé
- `05-information-donnees/entites-de-donnees/`

## Gabarit de fiche
```md
# Entité de données - <Nom>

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
- `documentation/togaf_standard_architecture_development_method-clean-consolidated/06-6-phase-c-information-systems-architectures-data-architecture.md` pour le contexte ADM principal ou l entite est typiquement analysee ou detaillee.

## Regle de transition documentaire
- `documentation/` est la source de verite du depot pour TOGAF.
- Les anciens chemins `doc/` et `docs/` ne doivent plus etre cites dans les skills TOGAF de ce depot.

