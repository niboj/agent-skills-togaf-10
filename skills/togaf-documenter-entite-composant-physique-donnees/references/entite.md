# Référence d'entité : Composant physique de données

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
- Composant physique de données --Decomposes--> Composant physique de données
- Composant physique de données --Realizes--> Composant logique de données
- Composant physique de données --Used by--> Composant applicatif physique

## Relations entrantes (source -> cible)
- Composant logique de données --Is realized by--> Composant physique de données
- Composant applicatif physique --Used by--> Composant physique de données
- Composant physique de données --Decomposes--> Composant physique de données

## Emplacement de dépôt recommandé
- `05-information-donnees/composants-physiques-donnees/`

## Gabarit de fiche
```md
# Composant physique de données - <Nom>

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
