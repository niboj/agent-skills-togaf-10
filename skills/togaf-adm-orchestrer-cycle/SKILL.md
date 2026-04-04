---
name: togaf-adm-orchestrer-cycle
description: Utiliser ce skill quand il faut piloter un cycle ADM TOGAF de bout en bout ou choisir la bonne phase a executer, surtout quand la demande parle de preparer l ADM, enchaîner les phases, verifier les dependances entre livrables, reutiliser le repository d architecture ou decider quelle phase lancer ensuite. Ne pas l utiliser pour produire directement un livrable detaille d une phase si la phase cible est deja connue.
---

# Skill: orchestrer un cycle ADM TOGAF

## But

Piloter un cycle ADM coherent, choisir la bonne phase a activer et maintenir la coherence entre phases, exigences, livrables et dependances.

## Quand utiliser

- Quand l utilisateur veut executer l ADM de facon guidee avec Codex.
- Quand il faut choisir la phase ADM appropriee a partir d un besoin encore flou.
- Quand plusieurs livrables de phases differentes doivent rester coherents.
- Quand il faut repartir le travail entre preparation, vision, architectures, roadmap, gouvernance et changement.

## Ne pas utiliser

- Ne pas utiliser ce skill pour produire le contenu detaille final d une phase si la phase cible est deja identifiee.

## Entrees

- Le mandat d architecture, la demande ou le probleme a traiter
- Les livrables ADM deja existants, s il y en a
- `references/cycle-adm.md`

## Procedure

1. Lire `references/cycle-adm.md`.
2. Identifier le point d entree reel dans le cycle ADM : capacite, vision, architecture, roadmap, gouvernance, changement ou exigences.
3. Verifier les prerequis minimaux de la phase envisagee et signaler les manques.
4. Choisir la skill `togaf-adm-*` la plus adaptee pour la phase ou sous-phase a executer.
5. Rappeler les entrees attendues, les sorties visees et les dependances amont et aval.
6. Si plusieurs phases sont concernees, proposer une sequence explicite avec points de passage et artefacts de tracabilite.
7. Maintenir un suivi des exigences et des decisions qui doivent etre reprises dans les phases suivantes.

## Validation

- La phase activee correspond au besoin reel et pas seulement au dernier mot cle du prompt.
- Les prerequis et sorties de phase sont explicites.
- Les dependances avec les autres phases sont mentionnees.
- Les exigences et changements a propager sont identifies.

## Sortie

- Une recommandation de phase ADM ou une sequence de phases.
- Une feuille de route de travail directement exploitable avec les skills de phase.

