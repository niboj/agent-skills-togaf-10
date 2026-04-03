# Référence d'entité : Mesure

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
- Mesure --Decomposes--> Mesure
- Mesure --Sets perfor mance cr iter ia for--> Objectif

## Relations entrantes (source -> cible)
- Mesure --Decomposes--> Mesure
- Objectif --Is tracked against--> Mesure

## Emplacement de dépôt recommandé
- `01-strategie/mesures/`

## Gabarit de fiche
```md
# Mesure - <Nom>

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
