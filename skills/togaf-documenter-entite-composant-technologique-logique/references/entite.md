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
- Composant technologique logique --Provides platfor m for--> Service métier
- Composant technologique logique --Ser ves--> Composant applicatif logique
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
