# Référence d'entité : Cours d'action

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
- Cours d'action --Influences--> Capacité métier
- Cours d'action --Influences--> Fonction
- Cours d'action --Influences--> Unité organisationnelle
- Cours d'action --Influences--> Produit
- Cours d'action --Influences--> Chaîne de valeur
- Cours d'action --Realizes--> But

## Relations entrantes (source -> cible)
- Capacité métier --Is influenced by--> Cours d'action
- Fonction --Is influenced by--> Cours d'action
- But --Is realized by--> Cours d'action
- Unité organisationnelle --Participates in--> Cours d'action
- Produit --Is produced by--> Cours d'action
- Chaîne de valeur --Is influenced by--> Cours d'action

## Emplacement de dépôt recommandé
- `01-strategie/cours-d-action/`

## Gabarit de fiche
```md
# Cours d'action - <Nom>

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
