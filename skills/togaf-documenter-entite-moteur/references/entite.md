# Référence d'entité : Moteur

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
- Moteur --Creates--> But
- Moteur --Decomposes--> Moteur
- Moteur --Motivates--> Unité organisationnelle

## Relations entrantes (source -> cible)
- Moteur --Decomposes--> Moteur
- But --Addresses--> Moteur
- Unité organisationnelle --Is motivated by--> Moteur

## Emplacement de dépôt recommandé
- `01-strategie/moteurs/`

## Gabarit de fiche
```md
# Moteur - <Nom>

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
