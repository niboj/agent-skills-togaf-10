# Skills TOGAF

Ce dossier contient les skills du depot pour produire, structurer ou verifier des artefacts TOGAF.

## Structure minimale

Chaque skill reside dans un dossier dedie:

```text
skills/
  nom-du-skill/
    SKILL.md
    references/
      ...
```

## Attentes de redaction

- Le `name` doit rester stable, explicite et aligne sur le nom du dossier.
- La `description` doit decrire quand utiliser le skill, pas seulement son theme.
- Le corps du `SKILL.md` doit guider l execution avec des etapes concretes et des controles qualite.
- Les references doivent contenir le detail source; le `SKILL.md` doit en extraire les consignes utiles a l activation et a l execution.

## Gabarit recommande

Un skill de ce depot devrait couvrir au minimum:

1. But
2. Quand utiliser
3. Entrees attendues
4. Procedure
5. Controles qualite
6. Sortie attendue
7. Cas limites ou points d attention
