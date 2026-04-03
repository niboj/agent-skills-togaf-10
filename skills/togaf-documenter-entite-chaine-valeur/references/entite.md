# Référence d'entité : Chaîne de valeur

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
- Chaîne de valeur --Involves--> Acteur
- Chaîne de valeur --Is enabled by--> Capacité métier
- Chaîne de valeur --Is influenced by--> Cours d'action
- Chaîne de valeur --Is operationalized by--> Processus
- Chaîne de valeur --Is tr iggered by--> Acteur

## Relations entrantes (source -> cible)
- Acteur --Perfor ms a task in--> Chaîne de valeur
- Capacité métier --Enables--> Chaîne de valeur
- Cours d'action --Influences--> Chaîne de valeur
- Processus --Operationalizes--> Chaîne de valeur

## Emplacement de dépôt recommandé
- `02-capacites-et-valeur/chaines-de-valeur/`

## Gabarit de fiche
```md
# Chaîne de valeur - <Nom>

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
