# Référence d'entité : Capacité

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Valeur d'affaires
- Incréments de maturité/qualité

## Relations sortantes (source -> cible)
- Capacité --Is delivered by--> Lot de travail

## Relations entrantes (source -> cible)
- Lot de travail --Delivers--> Capacité

## Emplacement de dépôt recommandé
- `02-capacites-et-valeur/capacites-entreprise/`

## Gabarit de fiche
```md
# Capacité - <Nom>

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
