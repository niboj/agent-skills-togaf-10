# Référence d'entité : Contrôle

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
- Contrôle --Ensures correct operation of--> Processus

## Relations entrantes (source -> cible)
- Processus --Is guided by--> Contrôle

## Emplacement de dépôt recommandé
- `03-organisation/controles/`

## Gabarit de fiche
```md
# Contrôle - <Nom>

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
