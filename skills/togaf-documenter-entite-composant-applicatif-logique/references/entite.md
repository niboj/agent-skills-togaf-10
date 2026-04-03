# Référence d'entité : Composant applicatif logique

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
- Composant applicatif logique --Communicates with--> Composant applicatif logique
- Composant applicatif logique --Decomposes--> Composant applicatif logique
- Composant applicatif logique --Implements--> Service d'application
- Composant applicatif logique --Is realized by--> Composant applicatif physique
- Composant applicatif logique --Is served by--> Composant technologique logique
- Composant applicatif logique --Used by--> Composant logique de données

## Relations entrantes (source -> cible)
- Service d'application --Is realized through--> Composant applicatif logique
- Composant applicatif logique --Communicates with--> Composant applicatif logique
- Composant applicatif logique --Decomposes--> Composant applicatif logique
- Composant logique de données --Uses--> Composant applicatif logique
- Composant technologique logique --Ser ves--> Composant applicatif logique
- Composant applicatif physique --Realizes--> Composant applicatif logique

## Emplacement de dépôt recommandé
- `06-applications/composants-logiques/`

## Gabarit de fiche
```md
# Composant applicatif logique - <Nom>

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
