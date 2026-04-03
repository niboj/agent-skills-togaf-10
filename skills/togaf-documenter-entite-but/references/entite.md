# Référence d'entité : But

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
- But --Addresses--> Moteur
- But --Decomposes--> But
- But --Is made specific--> Objectif
- But --Is realized by--> Cours d'action

## Relations entrantes (source -> cible)
- Cours d'action --Realizes--> But
- Moteur --Creates--> But
- But --Decomposes--> But
- Objectif --Realizes--> But

## Emplacement de dépôt recommandé
- `01-strategie/objectifs-strategiques/`

## Gabarit de fiche
```md
# But - <Nom>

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
