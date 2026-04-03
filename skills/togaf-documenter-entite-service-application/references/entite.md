# Référence d'entité : Service d'application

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
- Service d'application --Automates some or all of--> Service métier
- Service d'application --Is realized through--> Composant applicatif logique
- Service d'application --Is ser ved by--> Service technologique
- Service d'application --Used by--> Entité de données

## Relations entrantes (source -> cible)
- Service métier --Uses--> Service d'application
- Entité de données --Used by--> Service d'application
- Composant applicatif logique --Implements--> Service d'application
- Service technologique --Ser ves--> Service d'application

## Emplacement de dépôt recommandé
- `04-services/services-application/`

## Gabarit de fiche
```md
# Service d'application - <Nom>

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
