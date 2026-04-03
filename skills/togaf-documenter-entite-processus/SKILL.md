---
name: togaf-documenter-entite-processus
description: Utiliser ce skill quand il faut rediger ou completer une fiche TOGAF pour l entite Processus en francais a partir d un besoin de modelisation, d un atelier ou d un document source. Le skill aide a produire une fiche Markdown structuree avec attributs requis, relations de decomposition, orchestration, soutien et livraison, tracabilite et chemin de depot recommande.
---

# Skill : documenter l entite Processus

## But

Produire une fiche d architecture TOGAF complete pour l entite **Processus**.

## Quand utiliser

- Quand il faut documenter un processus metier ou organisationnel dans une cartographie TOGAF.
- Quand l utilisateur veut expliciter les relations d un processus avec acteurs, roles, produits, controles, fonctions, services metier et evenements.
- Quand une fiche processus doit etre structuree avant depot dans la structure cible.

## Entrees attendues

- Une description du processus, de son objectif ou de son contexte.
- Si disponible, les acteurs, roles, evenements, produits ou services relies.
- Le fichier `references/entite.md` comme reference normative locale.

## Procedure

1. Lire `references/entite.md` pour recenser les attributs de base, les relations autorisees et le chemin de depot recommande.
2. Completer les attributs minimaux `ID`, `Nom`, `Description`, `Categorie`, `Source` et `Proprietaire`.
3. Examiner les relations sortantes du processus et retenir uniquement celles qui sont soutenues par la source: decomposition, livraison de produit, generation ou resolution d evenement, orchestration, soutien ou operationalisation.
4. Examiner les relations entrantes et verifier la coherence avec les acteurs, roles, produits, controles, fonctions, services metier et chaines de valeur decrits dans la source.
5. Rediger la fiche en separant clairement relations entrantes et sortantes, puis completer la section de tracabilite.
6. Preparer le livrable pour depot dans `03-organisation/processus/`.

## Controles qualite

- Le processus est decrit comme une entite distincte d une fonction ou d un service metier.
- Les relations de decomposition ou de precedence entre processus restent coherentes et non contradictoires.
- Les relations avec produit, acteur et role sont justifiees par la source.
- La fiche permet de comprendre ce que le processus delivre, orchestre ou soutient.

## Sortie attendue

- Une fiche Markdown complete pour un Processus TOGAF.
- Une cartographie relationnelle exploitable sans surcharger la fiche de relations hypothetique.
- Un contenu directement deposable dans le chemin recommande.

## Cas limites

- Si la source decrit un enchainement d activites sans frontiere claire, expliciter l hypothese de delimitation du processus.
- Si un meme element peut etre modele comme fonction, service metier ou processus, noter le choix retenu et sa justification.
