# Référence d'entité : Objectif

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
- Objectif --Decomposes--> Objectif
- Objectif --Is tracked against--> Mesure
- Objectif --Realizes--> But

## Relations entrantes (source -> cible)
- But --Is made specific--> Objectif
- Mesure --Sets perfor mance cr iter ia for--> Objectif
- Objectif --Decomposes--> Objectif

## Emplacement de dépôt recommandé
- `01-strategie/objectifs-operatoires/`

## Gabarit de fiche
```md
# Objectif - <Nom>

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
