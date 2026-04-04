---
name: togaf-adm-commun-analyser-alternatives
description: Utiliser ce skill quand il faut analyser des alternatives d architecture dans les sections transverses de l ADM, surtout quand il faut comparer plusieurs options conformes a la vision, aux principes et aux exigences. Ne pas l utiliser pour un arbitrage purement financier hors contexte d architecture.
---

# Skill: commun analyser alternatives

## But

Produire un resultat exploitable pour analyser des alternatives d architecture, avec une procedure concise, des controles de coherence et une tracabilite vers les sources ADM pertinentes.

## Quand utiliser

- Quand la demande correspond a un sous-travail identifiable de les sections transverses de l ADM.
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

- Un livrable, une analyse ou une decision structuree pour `togaf-adm-commun-analyser-alternatives`.
