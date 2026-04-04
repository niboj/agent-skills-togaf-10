# Référence d'entité : Composant technologique logique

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
- Composant technologique logique --Decomposes--> Composant technologique logique
- Composant technologique logique --Is dependent on--> Composant technologique logique
- Composant technologique logique --Is realized by--> Composant technologique physique
- Composant technologique logique --Provides platform for--> Service métier
- Composant technologique logique --Serves--> Composant applicatif logique
- Composant technologique logique --Supplies--> Service technologique

## Relations entrantes (source -> cible)
- Service métier --Is implemented on--> Composant technologique logique
- Composant applicatif logique --Is served by--> Composant technologique logique
- Composant technologique logique --Decomposes--> Composant technologique logique
- Composant technologique logique --Is dependent on--> Composant technologique logique
- Composant technologique physique --Realizes--> Composant technologique logique
- Service technologique --Is supplied by--> Composant technologique logique

## Emplacement de dépôt recommandé
- `07-technologie/composants-logiques-technologie/`

## Gabarit de fiche
```md
# Composant technologique logique - <Nom>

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
- `documentation/togaf_standard_architecture_development_method-clean-consolidated/08-8-phase-d-technology-architecture.md` pour le contexte ADM principal ou l entite est typiquement analysee ou detaillee.

## Regle de transition documentaire
- `documentation/` est la source de verite du depot pour TOGAF.
- Les anciens chemins `doc/` et `docs/` ne doivent plus etre cites dans les skills TOGAF de ce depot.

