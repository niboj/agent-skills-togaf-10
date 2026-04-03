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
- Composant technologique physique --Ser ves--> Composant applicatif physique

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
