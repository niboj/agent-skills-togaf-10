# Référence d'entité : Composant applicatif logique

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
- Composant applicatif logique --Communicates with--> Composant applicatif logique
- Composant applicatif logique --Decomposes--> Composant applicatif logique
- Composant applicatif logique --Implements--> Service d'application
- Composant applicatif logique --Is realized by--> Composant applicatif physique
- Composant applicatif logique --Is served by--> Composant technologique logique
- Composant applicatif logique --Used by--> Composant logique de données

## Relations entrantes (source -> cible)
- Service d'application --Is realized through--> Composant applicatif logique
- Composant applicatif logique --Communicates with--> Composant applicatif logique
- Composant applicatif logique --Decomposes--> Composant applicatif logique
- Composant logique de données --Uses--> Composant applicatif logique
- Composant technologique logique --Serves--> Composant applicatif logique
- Composant applicatif physique --Realizes--> Composant applicatif logique

## Emplacement de dépôt recommandé
- `06-applications/composants-logiques/`

## Gabarit de fiche
```md
# Composant applicatif logique - <Nom>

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
- `documentation/togaf_standard_architecture_development_method-clean-consolidated/07-7-phase-c-information-systems-architectures-application-architecture.md` pour le contexte ADM principal ou l entite est typiquement analysee ou detaillee.

## Regle de transition documentaire
- `documentation/` est la source de verite du depot pour TOGAF.
- Les anciens chemins `doc/` et `docs/` ne doivent plus etre cites dans les skills TOGAF de ce depot.

