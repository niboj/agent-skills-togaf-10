# Référence d'entité : Rôle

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
- Rôle --Decomposes--> Rôle
- Rôle --Is perfor med by--> Acteur
- Rôle --Participates in--> Processus
- Rôle --Perfor ms--> Processus

## Relations entrantes (source -> cible)
- Acteur --Perfor ms task in--> Rôle
- Processus --Involves--> Rôle
- Processus --Is perfor med by--> Rôle
- Rôle --Decomposes--> Rôle

## Emplacement de dépôt recommandé
- `03-organisation/roles/`

## Gabarit de fiche
```md
# Rôle - <Nom>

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
