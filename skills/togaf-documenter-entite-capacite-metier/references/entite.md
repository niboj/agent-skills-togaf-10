# Référence d'entité : Capacité métier

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Aucun attribut additionnel (attributs de base uniquement)

## Relations sortantes (source -> cible)
- Capacité métier --Enables--> Chaîne de valeur
- Capacité métier --Is delivered by--> Fonction
- Capacité métier --Is influenced by--> Cours d'action
- Capacité métier --Is operationalized by--> Processus
- Capacité métier --Is used by--> Unité organisationnelle

## Relations entrantes (source -> cible)
- Cours d'action --Influences--> Capacité métier
- Fonction --Delivers--> Capacité métier
- Unité organisationnelle --Delivers--> Capacité métier
- Processus --Operationalizes--> Capacité métier
- Chaîne de valeur --Is enabled by--> Capacité métier

## Emplacement de dépôt recommandé
- `02-capacites-et-valeur/capacites-metier/`

## Gabarit de fiche
```md
# Capacité métier - <Nom>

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
