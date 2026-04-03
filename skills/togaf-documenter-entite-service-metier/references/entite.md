# Référence d'entité : Service métier

## Attributs de base TOGAF
- ID
- Nom
- Description
- Catégorie
- Source
- Propriétaire

## Attributs spécifiques recommandés
- Classe de standard
- Date de création du standard
- Date de dernière revue
- Date de prochaine revue
- Date de retrait

## Relations sortantes (source -> cible)
- Service métier --Consumes--> Service métier
- Service métier --Decomposes--> Service métier
- Service métier --Is accessed and updated through--> Entité de données
- Service métier --Is governed and measured by--> Contrat
- Service métier --Is implemented on--> Composant technologique logique
- Service métier --Is owned and governed by--> Unité organisationnelle
- Service métier --Is provided to--> Acteur
- Service métier --Is realized by--> Processus
- Service métier --Meets--> Qualité de service
- Service métier --Provides governed interface to access--> Fonction
- Service métier --Resolves--> Événement
- Service métier --Suppor ts--> Processus
- Service métier --Uses--> Service d'application

## Relations entrantes (source -> cible)
- Acteur --Consumes--> Service métier
- Service d'application --Automates some or all of--> Service métier
- Service métier --Consumes--> Service métier
- Service métier --Decomposes--> Service métier
- Contrat --Governs, measures--> Service métier
- Entité de données --Is accessed and updated through--> Service métier
- Événement --Is resolved by--> Service métier
- Fonction --Is bounded by--> Service métier
- Composant technologique logique --Provides platfor m for--> Service métier
- Unité organisationnelle --Owns and governs--> Service métier
- Processus --Decomposes--> Service métier
- Processus --Orchestrates--> Service métier

## Emplacement de dépôt recommandé
- `04-services/services-metier/`

## Gabarit de fiche
```md
# Service métier - <Nom>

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
