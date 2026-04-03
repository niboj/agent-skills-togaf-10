# Référence d'entité : Fonction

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
- Fonction --Communicates with--> Fonction
- Fonction --Decomposes--> Fonction
- Fonction --Decomposes--> Processus
- Fonction --Delivers--> Capacité métier
- Fonction --Is bounded by--> Service métier
- Fonction --Is influenced by--> Cours d'action
- Fonction --Is owned by--> Unité organisationnelle
- Fonction --Orchestrates--> Processus
- Fonction --Suppor ts--> Acteur

## Relations entrantes (source -> cible)
- Acteur --Interacts with--> Fonction
- Acteur --Perfor ms--> Fonction
- Capacité métier --Is delivered by--> Fonction
- Service métier --Provides governed interface to access--> Fonction
- Cours d'action --Influences--> Fonction
- Fonction --Communicates with--> Fonction
- Fonction --Decomposes--> Fonction
- Unité organisationnelle --Enables--> Fonction
- Processus --Is realized by--> Fonction
- Processus --Suppor ts--> Fonction

## Emplacement de dépôt recommandé
- `03-organisation/fonctions/`

## Gabarit de fiche
```md
# Fonction - <Nom>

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
