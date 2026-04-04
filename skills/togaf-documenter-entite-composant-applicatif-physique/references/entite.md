# Référence d'entité : Composant applicatif physique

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
- Composant applicatif physique --Communicates with--> Composant applicatif physique
- Composant applicatif physique --Decomposes--> Composant applicatif physique
- Composant applicatif physique --Is served by--> Composant technologique physique
- Composant applicatif physique --Realizes--> Composant applicatif logique
- Composant applicatif physique --Used by--> Composant physique de données

## Relations entrantes (source -> cible)
- Composant applicatif logique --Is realized by--> Composant applicatif physique
- Composant applicatif physique --Communicates with--> Composant applicatif physique
- Composant applicatif physique --Decomposes--> Composant applicatif physique
- Composant physique de données --Used by--> Composant applicatif physique
- Composant technologique physique --Serves--> Composant applicatif physique

## Emplacement de dépôt recommandé
- `06-applications/composants-physiques/`

## Gabarit de fiche
```md
# Composant applicatif physique - <Nom>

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

