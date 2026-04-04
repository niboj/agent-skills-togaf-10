# Exemple TOGAF ADM Plan De Migration

## Skills mobilisees

- `togaf-adm-opportunites-solutions-regrouper-paquets-travail`
- `togaf-adm-opportunites-solutions-generer-feuille-route`
- `togaf-adm-planification-migration-prioriser-portefeuille`
- `togaf-adm-planification-migration-rediger-plan-migration`

## Contexte

La cible est validee. L organisation doit migrer sans interrompre les services existants pendant les periodes de pointe.

## Extrait de plan

| Paquet | Description | Valeur affaires | Effort | Risque | Dependances |
|---|---|---|---|---|---|
| PT-01 | Normaliser les identifiants usager | Haute | Moyen | Moyen | Gouvernance des donnees |
| PT-02 | Mettre en place le service de suivi | Haute | Eleve | Moyen | PT-01 |
| PT-03 | Migrer progressivement les formulaires | Moyenne | Moyen | Faible | PT-02 |

### Transitions

- Transition 1 : coexistence des canaux actuels avec synchronisation minimale
- Transition 2 : bascule du suivi centralise
- Transition 3 : retrait progressif des composants redondants

## Gabarit associe

- `gabarits/togaf-adm-plan-migration.md`

