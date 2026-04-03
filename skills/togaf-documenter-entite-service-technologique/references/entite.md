# Référence d'entité : Service technologique

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Catégorie (taxonomie, ex. TRM adaptée)

## Relations sortantes (source -> cible)
- Service technologique --Is supplied by--> Composant technologique logique
- Service technologique --Ser ves--> Service d'application

## Relations entrantes (source -> cible)
- Service d'application --Is ser ved by--> Service technologique
- Composant technologique logique --Supplies--> Service technologique

## Emplacement de dépôt recommandé
- `04-services/services-technologiques/`

## Gabarit de fiche
```md
# Service technologique - <Nom>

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
