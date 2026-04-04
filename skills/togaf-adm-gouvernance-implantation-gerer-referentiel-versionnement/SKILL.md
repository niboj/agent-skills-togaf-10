---
name: togaf-adm-gouvernance-implantation-gerer-referentiel-versionnement
description: Utiliser ce skill quand il faut gerer le referentiel et le versionnement de gouvernance dans la phase G Implementation Governance, surtout quand il faut maintenir sous gouvernance les artefacts d implementation et leurs versions. Ne pas l utiliser pour un processus de versionnement outille complet sans conventions locales.
---

# Skill: gouvernance implantation gerer referentiel versionnement

## But

Produire un resultat exploitable pour gerer le referentiel et le versionnement de gouvernance, avec une procedure concise, des controles de coherence et une tracabilite vers les sources ADM pertinentes.

## Quand utiliser

- Quand la demande correspond a un sous-travail identifiable de la phase G Implementation Governance.
- Quand il faut structurer un livrable, une analyse ou une decision recurrente sans relancer toute la phase.
- Quand la sortie doit rester coherente avec les autres livrables ADM en amont et en aval.

## Entrees

- La demande utilisateur ou le mandat de travail
- Les livrables ADM deja disponibles, si presents
- `references/phase.md`

## Procedure

1. Lire `references/phase.md`.
2. Verifier les intrants minimaux, le contexte de phase et les dependances amont.
3. Identifier le livrable cible, la decision a prendre ou l analyse a produire.
4. Appliquer les etapes ADM pertinentes pour ce sous-travail, sans sortir du perimetre de la skill.
5. Rendre explicites les hypotheses, ecarts, risques, dependances et artefacts relies.
6. Verifier la coherence avec les exigences, la phase courante et les livrables deja existants.
7. Produire une sortie directement reutilisable dans le cycle ADM.

## Validation

- Le resultat reste borne au sous-travail vise.
- Les intrants manquants ou hypotheses sont signales explicitement.
- Les liens avec la phase ADM et les livrables relies sont visibles.
- La sortie peut etre reprise par une autre skill ADM sans retraitement majeur.

## Sortie

- Un livrable, une analyse ou une decision structuree pour `togaf-adm-gouvernance-implantation-gerer-referentiel-versionnement`.
