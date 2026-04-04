# Référence d'entité : Composant technologique physique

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
- Composant technologique physique --Decomposes--> Composant technologique physique
- Composant technologique physique --Is dependent on--> Composant technologique physique
- Composant technologique physique --Realizes--> Composant technologique logique
- Composant technologique physique --Serves--> Composant applicatif physique

## Relations entrantes (source -> cible)
- Composant technologique logique --Is realized by--> Composant technologique physique
- Composant applicatif physique --Is served by--> Composant technologique physique
- Composant technologique physique --Decomposes--> Composant technologique physique
- Composant technologique physique --Is dependent on--> Composant technologique physique

## Emplacement de dépôt recommandé
- `07-technologie/composants-physiques-technologie/`

## Gabarit de fiche
```md
# Composant technologique physique - <Nom>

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

