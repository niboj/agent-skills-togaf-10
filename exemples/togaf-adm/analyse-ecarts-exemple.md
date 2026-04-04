# Exemple TOGAF ADM Analyse Des Ecarts

## Skills mobilisees

- `togaf-adm-architecture-affaires-analyser-ecarts`
- `togaf-adm-architecture-donnees-analyser-ecarts`
- `togaf-adm-architecture-applicative-analyser-ecarts`
- `togaf-adm-architecture-technologique-analyser-ecarts`

## Contexte

Le parcours cible impose un dossier unique citoyen, alors que la situation actuelle repose sur trois applications et deux bases non synchronisees.

## Extrait de tableau des ecarts

| Ecart | Type | Description | Impact | Action candidate |
|---|---|---|---|---|
| E-01 | Metier | Absence de processus transversal de triage | Delai et erreurs de routage | Standardiser un processus cible |
| E-02 | Donnees | Identifiants usager differents selon les systemes | Doubles saisies et incoherence | Introduire une cle de rapprochement |
| E-03 | Applicatif | Aucun service commun de suivi | Information fragmentee | Creer un service de suivi central |
| E-04 | Technologique | Plateformes heterogenes non monitorées | Exploitation fragile | Definir une cible d hebergement commune |

## Gabarit associe

- `gabarits/togaf-adm-analyse-ecarts.md`

