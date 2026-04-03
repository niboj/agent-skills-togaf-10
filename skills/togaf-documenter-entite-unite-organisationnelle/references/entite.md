# Référence d'entité : Unité organisationnelle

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
- Unité organisationnelle --Contains--> Acteur
- Unité organisationnelle --Decomposes--> Unité organisationnelle
- Unité organisationnelle --Delivers--> Capacité métier
- Unité organisationnelle --Delivers--> Produit
- Unité organisationnelle --Enables--> Fonction
- Unité organisationnelle --Is motivated by--> Moteur
- Unité organisationnelle --Owns and governs--> Service métier
- Unité organisationnelle --Participates in--> Cours d'action

## Relations entrantes (source -> cible)
- Acteur --Belongs to--> Unité organisationnelle
- Capacité métier --Is used by--> Unité organisationnelle
- Service métier --Is owned and governed by--> Unité organisationnelle
- Cours d'action --Influences--> Unité organisationnelle
- Moteur --Motivates--> Unité organisationnelle
- Fonction --Is owned by--> Unité organisationnelle
- Unité organisationnelle --Decomposes--> Unité organisationnelle
- Produit --Is produced by--> Unité organisationnelle

## Emplacement de dépôt recommandé
- `03-organisation/unites-organisationnelles/`

## Gabarit de fiche
```md
# Unité organisationnelle - <Nom>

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
