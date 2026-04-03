# Référence d'entité : Composant logique de données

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
- Composant logique de données --Encapsulates--> Entité de données
- Composant logique de données --Is realized by--> Composant physique de données
- Composant logique de données --Uses--> Composant applicatif logique

## Relations entrantes (source -> cible)
- Entité de données --Resides within--> Composant logique de données
- Composant applicatif logique --Used by--> Composant logique de données
- Composant physique de données --Realizes--> Composant logique de données

## Emplacement de dépôt recommandé
- `05-information-donnees/composants-logiques-donnees/`

## Gabarit de fiche
```md
# Composant logique de données - <Nom>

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
