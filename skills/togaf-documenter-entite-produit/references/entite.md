# Référence d'entité : Produit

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
- Produit --Is produced by--> Cours d'action
- Produit --Is produced by--> Unité organisationnelle
- Produit --Is produced by--> Processus

## Relations entrantes (source -> cible)
- Cours d'action --Influences--> Produit
- Unité organisationnelle --Delivers--> Produit
- Processus --Delivers--> Produit

## Emplacement de dépôt recommandé
- `02-capacites-et-valeur/produits/`

## Gabarit de fiche
```md
# Produit - <Nom>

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
