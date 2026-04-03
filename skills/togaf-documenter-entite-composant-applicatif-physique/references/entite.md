# Référence d'entité : Composant applicatif physique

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
- Composant applicatif physique --Communicates with--> Composant applicatif physique
- Composant applicatif physique --Decomposes--> Composant applicatif physique
- Composant applicatif physique --Is served by--> Composant technologique physique
- Composant applicatif physique --Realizes--> Composant applicatif logique
- Composant applicatif physique --Used by--> Composant physique de données

## Relations entrantes (source -> cible)
- Composant applicatif logique --Is realized by--> Composant applicatif physique
- Composant applicatif physique --Communicates with--> Composant applicatif physique
- Composant applicatif physique --Decomposes--> Composant applicatif physique
- Composant physique de données --Used by--> Composant applicatif physique
- Composant technologique physique --Ser ves--> Composant applicatif physique

## Emplacement de dépôt recommandé
- `06-applications/composants-physiques/`

## Gabarit de fiche
```md
# Composant applicatif physique - <Nom>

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
