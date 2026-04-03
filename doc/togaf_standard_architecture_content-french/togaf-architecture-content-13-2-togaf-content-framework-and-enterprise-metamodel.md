# 2 Cadre de contenu TOGAF et métamodèle d'entreprise

## Métamodèle

## Aperçu

TOGAF ADM fournit un cycle de vie de processus pour créer et gérer des architectures au sein d'une entreprise. À chaque phase de l'ADM, une discussion sur les entrées, les sorties et les étapes décrit un certain nombre de produits ou d'artefacts (artifacts) de travail architectural, tels que le processus et l'application.

Le cadre de contenu et le métamodèle (metamodel) d'entreprise (enterprise metamodel) fournis ici définissent une structure formelle pour ces termes afin de garantir la cohérence au sein de l'ADM et également de fournir des conseils aux organisations qui souhaitent mettre en œuvre leur architecture au sein d'un outil d'architecture.

Le cadre de contenu définit un cadre de catégorisation à utiliser pour structurer la description de l'architecture, le produit de travail utilisé pour exprimer une architecture et la collection de modèles qui décrivent l'architecture.

Le métamodèle (metamodel) d'entreprise (enterprise metamodel) définit les types d'entités à apparaître dans les modèles qui décrivent l'entreprise, ainsi que les relations entre ces entités.

La norme TOGAF comprend le métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF qui capture les entités et les relations susceptibles d'être rencontrées dans la majorité des entreprises. Ceci peut être utilisé comme base pour développer un métamodèle (metamodel) spécifique à l'organisation lors de l'établissement de la capacité d'architecture d'entreprise dans la phase préliminaire et fournit également le contexte pour les artefacts (artifacts) spécifiques référencés dans les descriptions des phases ADM et décrits en détail au chapitre 3.

Lors du développement d'un métamodèle (metamodel) spécifique à l'organisation, les architectes peuvent choisir de ne pas inclure les entités et les relations du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF qui ne sont pas pertinentes et/ou d'ajouter des entités et des relations supplémentaires.

Cette section fournit un aperçu du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF. Les sections suivantes abordent chaque domaine du métamodèle (metamodel) plus en détail.

## Présentation du métamodèle d'entreprise TOGAF

Le métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF comprend un ensemble d'entités, définies dans la section 2.4, qui permettent aux concepts architecturaux d'être capturés, stockés, filtrés, interrogés et représentés d'une manière qui prend en charge la cohérence, l'exhaustivité et la traçabilité.

Le mécanisme de catégorisation du Content Framework peut être utilisé pour structurer une représentation du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF, comme le montre la figure 2-1.

Figure 2-1 Utilisation du cadre de contenu pour structurer le métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF

![Image extraite page 20](../togaf_standard_architecture_content/images/image-002.png)

## Détail du métamodèle

Les relations entre les entités du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF sont illustrées dans la figure 2-2.

Figure 2-2 Relations entre les entités dans le métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF

![Image extraite page 21](../togaf_standard_architecture_content/images/image-003.png)

## Détail du métamodèle

Le tableau suivant répertorie et décrit les entités du métamodèle (metamodel) d'entreprise (enterprise metamodel).

## Entité métamodèle
## Description
## Acteur
Une personne, une organisation ou un système qui a un rôle qui lance ou interagit avec des activités ; par exemple, un représentant commercial qui se déplace pour rendre visite aux clients. Les acteurs peuvent être internes ou externes à une organisation. Dans l'industrie automobile, un équipementier d'origine serait considéré comme un acteur par un concessionnaire automobile qui interagit avec ses activités de chaîne d'approvisionnement.
## Service d'application
Les éléments automatisés d’un service métier. Un service d'application peut fournir ou prendre en charge une partie ou la totalité d'un ou plusieurs services commerciaux.
## Hypothèse
Un énoncé de fait probable qui n’a pas été entièrement validé à ce stade, en raison de contraintes extérieures. Par exemple, on peut supposer qu'une application existante prendra en charge un certain ensemble d'exigences (requirements) fonctionnelles, même si ces exigences (requirements) n'ont pas encore été validées individuellement.
## Capacité commerciale
Capacité particulière qu'une entreprise peut posséder ou échanger pour atteindre un objectif particulier. Informations commerciales Représentent un concept et sa sémantique utilisés au sein de l'entreprise.
## Services aux entreprises
Soutenir l'entreprise en encapsulant un élément unique du comportement de l'entreprise ; un service offert à l'extérieur de l'entreprise peut être appuyé par des services aux entreprises.
## Capacité
Capacité que possède une organisation, une personne ou un système.

Remarque : Il s’agit d’une définition à usage général. Voir Capacité métier pour savoir comment ce concept est affiné pour être utilisé dans l'architecture métier.

## Contrainte
Facteur externe qui empêche une organisation de poursuivre des approches particulières pour atteindre ses objectifs. Par exemple, les données clients ne sont pas harmonisées au sein de l'organisation, au niveau régional ou national, ce qui limite la capacité de l'organisation à offrir un service client efficace.
## Contrat
Un accord entre un consommateur et un fournisseur qui établit des paramètres fonctionnels et non fonctionnels pour l'interaction. Cela s'applique à tous les types d'interactions de services au sein du métamodèle (metamodel).
## Contrôle
Étape de prise de décision accompagnée d'une logique de décision, utilisée pour déterminer l'approche d'exécution d'un processus ou pour garantir qu'un processus est conforme aux critères de gouvernance (governance). Par exemple, un contrôle d'approbation sur le processus de traitement de la demande d'achat qui vérifie si la valeur totale de la demande se situe dans les limites d'approbation du demandeur ou si elle doit être transmise à une autorité supérieure.
## Plan d'action
Direction et orientation fournies par les buts et objectifs stratégiques, souvent pour fournir la proposition de valeur caractérisée dans le modèle commercial.
## Entité de données
Représente des données reconnues par l'entreprise comme un concept distinct.

### Tableau 1 (page 22)

| Entité métamodèle (metamodel) | Descriptif |
| --- | --- |
| Acteur | Une personne, une organisation ou un système qui a un rôle qui lance ou interagit avec des activités ; par exemple, un représentant commercial qui se déplace pour rendre visite aux clients. Les acteurs peuvent être internes ou externes à une organisation. Dans l'industrie automobile, un équipementier d'origine serait considéré comme un acteur par un concessionnaire automobile qui interagit avec ses activités de chaîne d'approvisionnement. |
| Service de candidatures | Les éléments automatisés d’un service métier. Un service d'application peut fournir ou prendre en charge une partie ou la totalité d'un ou plusieurs services commerciaux. |
| Hypothèse | Un énoncé de fait probable qui n’a pas été entièrement validé à ce stade, en raison de contraintes extérieures. Par exemple, on peut supposer qu'une application existante prendra en charge un certain ensemble d'exigences (requirements) fonctionnelles, même si ces exigences (requirements) n'ont pas encore été validées individuellement. |
| Capacité commerciale | Capacité particulière qu'une entreprise peut posséder ou échanger pour atteindre un objectif particulier. |
| Informations commerciales | Représente un concept et sa sémantique utilisé au sein de l'entreprise. |
| Services aux entreprises | Soutenir l'entreprise en encapsulant un élément unique du comportement de l'entreprise ; un service offert à l'extérieur de l'entreprise peut être appuyé par des services aux entreprises. |
| Capacité | Capacité que possède une organisation, une personne ou un système. Remarque : Il s’agit d’une définition à usage général. Voir Capacité métier pour savoir comment ce concept est affiné pour être utilisé dans l'architecture métier. |
| Contrainte | Facteur externe qui empêche une organisation de poursuivre des approches particulières pour atteindre ses objectifs. Par exemple, les données clients ne sont pas harmonisées au sein de l'organisation, au niveau régional ou national, ce qui limite la capacité de l'organisation à offrir un service client efficace. |
| Contrat | Un accord entre un consommateur et un fournisseur qui établit des paramètres fonctionnels et non fonctionnels pour l'interaction. Cela s'applique à tous les types d'interactions de services au sein du métamodèle (metamodel). |
| Contrôle | Étape de prise de décision accompagnée d'une logique de décision, utilisée pour déterminer l'approche d'exécution d'un processus ou pour garantir qu'un processus est conforme aux critères de gouvernance (governance). Par exemple, un contrôle d'approbation sur le processus de traitement de la demande d'achat qui vérifie si la valeur totale de la demande se situe dans les limites d'approbation du demandeur ou si elle doit être transmise à une autorité supérieure. |
| Plan d'action | Direction et orientation fournies par les buts et objectifs stratégiques, souvent pour fournir la proposition de valeur caractérisée dans le modèle commercial. |
| Entité de données | Représente des données reconnues par l'entreprise comme un concept distinct. |

## Entités métamodèles

## Entité métamodèle
## Description
## Pilote
Condition externe ou interne qui motive l’organisation à définir ses objectifs. Un exemple de facteur externe est un changement dans la réglementation ou les règles de conformité qui, par exemple, nécessitent des changements dans la manière dont une organisation fonctionne ; c'est-à-dire Sarbanes-Oxley aux États-Unis.
## Événement
Un changement d’état organisationnel qui déclenche des événements de traitement ; peuvent provenir de l’intérieur ou de l’extérieur de l’organisation et peuvent être résolus à l’intérieur ou à l’extérieur de l’organisation.
## Fonction
Un ensemble de comportements commerciaux basés sur un ensemble de critères choisis. Les fonctions sont généralement étroitement liées aux unités organisationnelles.
## Écart
Une déclaration de différence entre deux États. Utilisé dans le contexte de l'analyse des écarts, où la différence entre l'architecture de base et l'architecture cible est identifiée.

Remarque : L'analyse des écarts est décrite dans la norme TOGAF - Techniques ADM.

## Objectif
Une déclaration d'intention ou d'orientation de haut niveau pour une organisation. Généralement utilisé pour mesurer le succès d’une organisation.
## Localisation
Un lieu où se déroulent des activités. Les emplacements peuvent être composés et décomposés.
## Application logique
## Composant
Une encapsulation des fonctionnalités d'application qui est définissable par les services offerts et les données gérées, indépendamment de la mise en œuvre et de la technologie.
## Données logiques
## Composant
Une structure de données composée d'entités de données logiquement liées.

## Technologie logique
## Composant
## Une encapsulation de la technologie indépendante de la mise en œuvre
services.
## Mesure
Indicateur ou facteur qui peut être suivi, généralement de façon continue, pour déterminer le succès ou l'alignement sur les objectifs et les buts.
## Objectif
Un objectif organisationnel déclaré de manière simple, mesurable, exploitable, réaliste et limitée dans le temps (SMART). Par exemple, « Augmenter l'utilisation des capacités de 30 % d'ici la fin de l'année, pour soutenir l'augmentation prévue de la part de marché ».
## Unité organisationnelle
Une unité autonome de ressources avec des buts, des objectifs et des mesures. Les unités organisationnelles peuvent inclure des parties externes et des organisations partenaires commerciales.
## Application physique
## Composant
Réalisation d'une fonctionnalité d'application logique utilisant des composants de fonctionnalité dans des applications qui peuvent être louées, achetées ou construites.
## Données physiques
## Composant
Structure de données qui réalise des composants de données logiques associés représentés dans le format ou le schéma requis par une technologie particulière.
## Technologie physique
## Composant
Réalisation d'une fonctionnalité technologique logique utilisant un produit technologique particulier qui peut être déployé.

### Tableau 1 (page 23)

| Entité métamodèle (metamodel) | Descriptif |
| --- | --- |
| Chauffeur | Condition externe ou interne qui motive l’organisation à définir ses objectifs. Un exemple de facteur externe est un changement dans la réglementation ou les règles de conformité qui, par exemple, nécessitent des changements dans la manière dont une organisation fonctionne ; c'est-à-dire Sarbanes-Oxley aux États-Unis. |
| Événement | Un changement d’état organisationnel qui déclenche des événements de traitement ; peuvent provenir de l’intérieur ou de l’extérieur de l’organisation et peuvent être résolus à l’intérieur ou à l’extérieur de l’organisation. |
| Fonction | Un ensemble de comportements commerciaux basés sur un ensemble de critères choisis. Les fonctions sont généralement étroitement liées aux unités organisationnelles. |
| Écart | Une déclaration de différence entre deux États. Utilisé dans le contexte de l'analyse des écarts, où la différence entre l'architecture de base et l'architecture cible est identifiée. Remarque : L'analyse des écarts est décrite dans la norme TOGAF - Techniques ADM. |
| Objectif | Une déclaration d'intention ou d'orientation de haut niveau pour une organisation. Généralement utilisé pour mesurer le succès d’une organisation. |
| Localisation | Un lieu où se déroulent des activités. Les emplacements peuvent être composés et décomposés. |
| Composant d'application logique | Une encapsulation des fonctionnalités d'application qui est définissable par les services offerts et les données gérées, indépendamment de la mise en œuvre et de la technologie. |
| Composant de données logiques | Une structure de données composée d'entités de données logiquement liées. |
| Composant technologique logique | Une encapsulation de services technologiques indépendante de la mise en œuvre. |
| Mesurer | Indicateur ou facteur qui peut être suivi, généralement de façon continue, pour déterminer le succès ou l'alignement sur les objectifs et les buts. |
| Objectif | Un objectif organisationnel déclaré de manière simple, mesurable, exploitable, réaliste et limitée dans le temps (SMART). Par exemple, « Augmenter l'utilisation des capacités de 30 % d'ici la fin de l'année, pour soutenir l'augmentation prévue de la part de marché ». |
| Unité organisationnelle | Une unité autonome de ressources avec des buts, des objectifs et des mesures. Les unités organisationnelles peuvent inclure des parties externes et des organisations partenaires commerciales. |
| Composant d'application physique | Réalisation d'une fonctionnalité d'application logique utilisant des composants de fonctionnalité dans des applications qui peuvent être louées, achetées ou construites. |
| Composant de données physiques | Structure de données qui réalise des composants de données logiques associés représentés dans le format ou le schéma requis par une technologie particulière. |
| Composante de technologie physique | Réalisation d'une fonctionnalité technologique logique utilisant un produit technologique particulier qui peut être déployé. |

## Entités métamodèles

## Entité métamodèle
## Description
## Principe
Une déclaration d’intention qualitative à laquelle doit répondre l’architecture. Il y a au moins une justification à l’appui et une mesure d’importance.

Remarque : Un exemple d'ensemble de principes d'architecture est défini dans la norme TOGAF - Techniques ADM.

## Processus
Un processus représente une séquence d'activités qui, ensemble, atteignent un résultat spécifié, peuvent être décomposées en sous-processus et peuvent montrer le fonctionnement d'une capacité ou d'un service métier (au niveau de détail suivant).

Les processus peuvent également être utilisés pour relier les organisations, les capacités commerciales, les services et les processus. Un processus peut réaliser un service et/ou orchestrer des services subordonnés.
## Produit
Un résultat généré par l’entreprise à proposer aux clients. Les produits comprennent des matériaux et/ou des services.
## Exigence
Une déclaration quantitative des besoins commerciaux auxquels doit répondre une architecture ou un lot de travaux particulier.
## Rôle
Le comportement habituel ou attendu d'un acteur, ou le rôle que joue quelqu'un ou quelque chose dans un processus ou un événement particulier. Un acteur peut avoir plusieurs rôles.

Voir aussi Acteur.
## Qualité du service
Configuration d'exigences (requirements) ou d'attributs non fonctionnels pouvant être attribués à un service métier, une application ou un service technologique.
## Service technologique
Capacité technique requise pour fournir une infrastructure habilitante qui prend en charge la fourniture d'applications.
## Flux de valeur
Représentation d'un ensemble d'activités de bout en bout qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.
## Lot de travaux
Un ensemble d'actions identifiées pour atteindre un ou plusieurs objectifs de l'entreprise. Un lot de travaux peut faire partie d'un projet, d'un projet complet ou d'un programme.

### Tableau 1 (page 24)

| Entité métamodèle (metamodel) | Descriptif |
| --- | --- |
| Principe | Une déclaration d’intention qualitative à laquelle doit répondre l’architecture. Il y a au moins une justification à l’appui et une mesure d’importance. Remarque : Un exemple d'ensemble de principes d'architecture est défini dans la norme TOGAF - Techniques ADM. |
| Processus | Un processus représente une séquence d'activités qui, ensemble, atteignent un résultat spécifié, peuvent être décomposées en sous-processus et peuvent montrer le fonctionnement d'une capacité ou d'un service métier (au niveau de détail suivant). Les processus peuvent également être utilisés pour relier les organisations, les capacités commerciales, les services et les processus. Un processus peut réaliser un service et/ou orchestrer des services subordonnés. |
| Produit | Un résultat généré par l’entreprise à proposer aux clients. Les produits comprennent des matériaux et/ou des services. |
| exigence (requirement) | Une déclaration quantitative des besoins commerciaux auxquels doit répondre une architecture ou un lot de travaux particulier. |
| Rôle | Le comportement habituel ou attendu d'un acteur, ou le rôle que joue quelqu'un ou quelque chose dans un processus ou un événement particulier. Un acteur peut avoir plusieurs rôles. Voir aussi Acteur. |
| Qualité des services | Configuration d'exigences (requirements) ou d'attributs non fonctionnels pouvant être attribués à un service métier, une application ou un service technologique. |
| Service technologique | Capacité technique requise pour fournir une infrastructure habilitante qui prend en charge la fourniture d'applications. |
| flux de valeur (value streams) | Représentation d'un ensemble d'activités de bout en bout qui créent un résultat global pour un client, une partie prenante ou un utilisateur final. |
| Lot de travaux | Un ensemble d'actions identifiées pour atteindre un ou plusieurs objectifs de l'entreprise. Un lot de travaux peut faire partie d'un projet, d'un projet complet ou d'un programme. |

## Attributs du métamodèle

Le tableau suivant présente les attributs typiques de chacune des entités de métamodèle (metamodel) décrites précédemment.

## Métamodèle
## Entité
## Attribut
## Description
## Toutes les entités du métamodèle
## identifiant
## Identifiant unique du
entité architecturale.
## Nom
## Nom bref de l'architecture
entité.
## Description
## Description textuelle du
entité architecturale.
## Catégorie
## Catégorisation définissable par l'utilisateur
taxonomie pour chaque entité du métamodèle (metamodel).
##Source
## Emplacement d'où le
des informations ont été recueillies.
## Propriétaire
Propriétaire de l'entité d'architecture.
## Capacité
## Valeur commerciale
## Décrit comment cette capacité
apporte de la valeur à l’entreprise.
## Incréments
Répertorie les niveaux de maturité/qualité possibles pour la fonctionnalité.
## Contrainte
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Écart
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Localisation
## Catégorie
## Les catégories suivantes de
Emplacement applicable : Région (s'applique à un groupe de pays ou de territoires ; par exemple, l'Asie du Sud-Est, le Royaume-Uni et l'Irlande), Pays (s'applique à un seul pays ; par exemple, les États-Unis), Bâtiment (s'applique à un site d'exploitation ; lorsque plusieurs bureaux sont regroupés dans une seule ville, cette catégorie peut représenter une ville) et Emplacement spécifique (s'applique à tout emplacement spécifique dans un bâtiment, tel qu'une salle de serveurs). La nature de l'entreprise peut introduire d'autres emplacements : navire ou port pour une compagnie de ferry, mine pour une société aurifère, voiture pour une force de police, hôtel pour les travailleurs itinérants de toute entreprise, et ainsi de suite.

### Tableau 1 (page 25)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
| Toutes les entités du métamodèle (metamodel) | ID Nom Descr iption Catégorie Source Propriétaire | Identifiant unique de l'entité d'architecture. Nom bref de l'entité d'architecture. Description textuelle de l’entité architecturale. Taxonomie de catégorisation définissable par l'utilisateur pour chaque entité de métamodèle (metamodel). Lieu à partir duquel les informations ont été collectées. Propriétaire de l'entité d'architecture. |
| Capacité | Augmentations de valeur commerciale | Décrit comment cette fonctionnalité apporte de la valeur à l'entreprise. Répertorie les niveaux de maturité/qualité possibles pour la fonctionnalité. |
| Contrainte | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Écart | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Localisation | Catégorie | Les catégories d'emplacement suivantes s'appliquent : Région (s'applique à un groupe de pays ou de territoires ; par exemple, l'Asie du Sud-Est, le Royaume-Uni et l'Irlande), Pays (s'applique à un seul pays ; par exemple, les États-Unis), Bâtiment (s'applique à un site d'exploitation ; lorsque plusieurs bureaux sont regroupés dans une seule ville, cette catégorie peut représenter une ville) et Emplacement spécifique (s'applique à tout emplacement spécifique dans un bâtiment, tel qu'une salle de serveurs). La nature de l'entreprise peut introduire d'autres emplacements : navire ou port pour une compagnie de ferry, mine pour une société aurifère, voiture pour une force de police, hôtel pour les travailleurs itinérants de toute entreprise, et ainsi de suite. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Principe
## Catégorie
## Les catégories suivantes de
Principe applicable : principe directeur, principe commercial, principe des données, principe d'application, principe d'intégration, principe technologique.
## Priorité
## Priorité de ce principe relative
à d'autres principes.
## Déclaration de principe
## Déclaration de ce que le principe
est.
## Justification
## Déclaration expliquant pourquoi le principe est
requis et le résultat souhaité à atteindre.
## implications
## Déclaration de ce que le principe
signifie en termes pratiques.
## Métrique
## Identifie les mécanismes qui
être utilisé pour mesurer si le principe a été respecté ou non.
## Exigence
## Énoncé du besoin
## Déclaration de ce que le
l’exigence (requirement) est, y compris une définition indiquant si l’exigence (requirement) doit être satisfaite, devrait être satisfaite ou peut être satisfaite.
## Justification
## Déclaration expliquant pourquoi le
exigence (requirement) existe.
## Critères d'acceptation entre autres
## Les paramètres qui seront
remplie si l'exigence (requirement) est remplie, ainsi que les tests qui seront effectués pour évaluer l'état des paramètres.
## Acteur
# ETP
## Nombre estimé d'ETP qui
fonctionner comme cet acteur.
## Objectif de l'acteur
Objectifs que cet acteur a, en termes généraux.
## Tâches d'acteur
Tâches que cet acteur accomplit, en termes généraux.
## Services aux entreprises
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
## Si le service métier est un
norme, lorsque la norme a été créée.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.

### Tableau 1 (page 26)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
| Principe | Catégorie Priorité Énoncé de principe Justification Implication Métrique | Les catégories de principes suivantes s'appliquent : principe directeur, principe commercial, principe des données, principe d'application, principe d'intégration, principe technologique. Priorité de ce principe par rapport aux autres principes. Énoncé de ce qu'est le principe. Énoncé de la raison pour laquelle le principe est requis et du résultat souhaité à atteindre. Énoncé de ce que le principe signifie en termes pratiques. Identifie les mécanismes qui seront utilisés pour mesurer si le principe a été respecté ou non. |
| exigence (requirement) | Énoncé des besoins Justification Critères d'acceptation | Énoncé de ce qu'est l'exigence (requirement), y compris une définition indiquant si l'exigence (requirement) doit être satisfaite, devrait être satisfaite ou peut être satisfaite. Déclaration expliquant pourquoi l'exigence (requirement) existe. Les paramètres qui seront remplis si l'exigence (requirement) est satisfaite, ainsi que les tests qui seront effectués pour évaluer l'état des paramètres. |
| Acteur | # ETP Objectif de l'acteur Tâches de l'acteur | Nombre estimé d'ETP qui agissent en tant qu'acteur. Objectifs que cet acteur a, en termes généraux. Tâches que cet acteur accomplit, en termes généraux. |
| Services aux entreprises | Classe de normes Date de création de la norme Date de la dernière révision de la norme | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le service métier est un standard, date de création du standard. Date de la dernière révision de la norme. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Contrat
## Caractéristiques du comportement
## Comportement fonctionnel à adopter
pris en charge dans le cadre du contrat. Nom du service « appelant » Service consommateur. Nom du service "appelé" Service fournissant.
## Caractéristiques de la qualité du service
## Comportement non fonctionnel à être
pris en charge dans le cadre du contrat.
## Caractéristiques de disponibilité
## Degré auquel quelque chose est
disponible pour utilisation.
## Délais de service
## Heures pendant lesquelles le service
doit être disponible.
## Caractéristiques de gérabilité
## Capacité à recueillir des informations
sur l'état de quelque chose et le contrôler.
## Caractéristiques de facilité de service
## Capacité à identifier les problèmes et
prendre des mesures correctives, telles que réparer ou mettre à niveau un composant dans un système en cours d'exécution.
## Caractéristiques des performances
## Capacité d'un composant à
exécuter ses tâches dans un délai approprié.
## Exigences de réponse
## Délais de réponse du service
Le fournisseur doit se réunir pour des opérations particulières.
## Caractéristiques de fiabilité
Résistance à l'échec.
## Qualité des informations requise
## Exigences contractuelles sur
l'exactitude et l'exhaustivité des informations.
## Exigences en matière de contrôle des contrats
## Niveau de gouvernance et
application des paramètres contractuels pour la prestation globale.
## Exigences de contrôle des résultats
## Mesures en place pour garantir
que chaque demande de service répond aux critères contractuels, entre autres.
## Caractéristiques de récupérabilité
## Possibilité de restaurer un système vers un
état de fonctionnement après une interruption.
## Caractéristiques de localisation
## Capacité d'un système à être trouvé
en cas de besoin.

### Tableau 1 (page 27)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Date de la prochaine révision standard Date de retrait | Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Contrat | Caractéristiques de comportement Nom du service "appelant" Nom du service "appelé" Caractéristiques de qualité de service Caractéristiques de disponibilité Temps de service Caractéristiques de gérabilité Caractéristiques de maniabilité de service Caractéristiques de performance exigences (requirements) de réponse Caractéristiques de fiabilité Qualité de l'information requise exigences (requirements) de contrôle du contrat exigences (requirements) de contrôle des résultats Caractéristiques de récupérabilité Caractéristiques de repérage | Comportement fonctionnel à soutenir dans le cadre du contrat. Service consommateur. Fournir un service. Comportements non fonctionnels à soutenir dans le cadre du contrat. Degré selon lequel quelque chose est disponible pour utilisation. Heures pendant lesquelles le service doit être disponible. Capacité à recueillir des informations sur l’état de quelque chose et à les contrôler. Capacité à identifier les problèmes et à prendre des mesures correctives, comme réparer ou mettre à niveau un composant dans un système en cours d'exécution. Capacité d'un composant à effectuer ses tâches dans un délai approprié. Délais de réponse que le prestataire doit respecter pour des opérations particulières. Résistance à l'échec. exigences (requirements) contractuelles concernant l'exactitude et l'exhaustivité des informations. Niveau de gouvernance (governance) et d'application appliqué aux paramètres contractuels pour le service global. Mesures en place pour garantir que chaque demande de service répond aux critères contractuels. Possibilité de restaurer un système à un état de fonctionnement après une interruption. Capacité d'un système à être trouvé en cas de besoin. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Caractéristiques de sécurité
## Capacité d'un système à empêcher
accès non autorisé aux fonctions et aux données.
## Caractéristiques de confidentialité
## Protection des données contre
accès non autorisé.
## Caractéristiques d'intégrité
## Capacité d'un système à assurer
ces données n'ont pas été corrompues.
## Caractéristiques de crédibilité
## Capacité d'un système à assurer
que le service demande ou émane d'une source autorisée.
## Caractéristiques de localisation
## Capacité d'un service à prendre en charge
variantes localisées pour différents groupes de consommateurs. Caractéristiques d'internationalisation Capacité d'un service à prendre en charge les variations internationales dans la logique métier et la représentation des données (telles que le jeu de caractères).
## Caractéristiques d'interopérabilité
## Capacité du service à
interopérer avec différents environnements techniques, à l’intérieur et à l’extérieur de l’organisation.
## Caractéristiques d'évolutivité
## Capacité du service à croître ou
réduire ses performances ou sa capacité de manière appropriée aux exigences (requirements) de l'environnement dans lequel il opère.
## Caractéristiques de portabilité
Des données, des personnes, des applications et des composants.
## Caractéristiques d'extensibilité
## Possibilité d'accepter de nouveaux
fonctionnalité.
## Caractéristiques de capacité
## Capacité souscrite du
prestataire de services pour répondre aux demandes.
## Débit
Capacité de débit requise.
## Période de débit
## Délai nécessaire pour livrer
capacité de débit.
## Croissance
## Taux de croissance futur attendu de
demande de service.
## Période de croissance
## Délai nécessaire pour atteindre
le taux de croissance attendu.
## Profil de pointe à court terme m
## Profil à court terme du pic
trafic de services.
## Profil de pointe à long terme
## Profil à long terme du pic
trafic de services.

### Tableau 1 (page 28)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Caractéristiques de sécurité Caractéristiques de confidentialité Caractéristiques d'intégrité Caractéristiques de crédibilité Caractéristiques de localisation Caractéristiques d'internationalisation Caractéristiques d'interopérabilité Caractéristiques d'évolutivité Caractéristiques de portabilité Caractéristiques d'extensibilité Caractéristiques de capacité Débit Période de débit Croissance Période de croissance Profil de pointe à court terme Profil de pointe à long terme | Capacité d'un système à empêcher l'accès non autorisé aux fonctions et aux données. Protection des données contre tout accès non autorisé. Capacité d'un système à garantir que les données n'ont pas été corrompues. Capacité d'un système à garantir que le service demande ou provient d'une source autorisée. Capacité d'un service à prendre en charge des variantes localisées pour différents groupes de consommateurs. Capacité d'un service à prendre en charge les variations internationales de la logique métier et de la représentation des données (telles que le jeu de caractères). Capacité du service à interopérer avec différents environnements techniques, à l'intérieur et à l'extérieur de l'organisation. Capacité du service à accroître ou à réduire ses performances ou sa capacité en fonction des exigences (requirements) de l'environnement dans lequel il opère. Des données, des personnes, des applications et des composants. Capacité à accepter de nouvelles fonctionnalités. Capacité contractuelle du prestataire de services à répondre aux demandes. Capacité de débit requise. Période nécessaire pour fournir la capacité de débit. Taux de croissance futur attendu de la demande de service. Période nécessaire pour atteindre le taux de croissance attendu. Profil à court terme du trafic de pointe. Profil à long terme du trafic de pointe. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Contrôle
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Pilote
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Événement
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Fonction
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Objectif
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Mesure
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Objectif
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Unité organisationnelle
## Effectif
## Nombre d'ETP travaillant au sein
l'organisation.
## Processus
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Criticité du processus
## Criticité de ce processus pour
opérations commerciales.
## Manuel ou automatisé
## Si ce processus est
pris en charge par le service informatique ou est un processus manuel.
## Processus volumétrique
## Données sur la fréquence du processus
exécution.

### Tableau 1 (page 29)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
| Contrôle | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Chauffeur | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Événement | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Fonction | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Objectif | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Mesurer | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Objectif | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Unité organisationnelle | Effectif | Nombre d'ETP travaillant au sein de l'organisation. |
| Processus | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait Criticité du processus Manuel ou automatisé Volumétrie du processus | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. Criticité de ce processus pour les opérations commerciales. Que ce processus soit pris en charge par l'informatique ou qu'il s'agisse d'un processus manuel. Données sur la fréquence d'exécution du processus. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Produit
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Rôle
## Nombre estimé d'ETP qui
exercer ce rôle
## Cette entité métamodèle n'a que
attributs de base.
## Qualité du service
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Service
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Classe de normes de composants d'application
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Service d'application
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Classe de normes
## Application logique
## Composant
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.

### Tableau 1 (page 30)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
| Produit | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Rôle | Nombre estimé d'ETP exerçant ce rôle | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Qualité des services | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Service | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Composant applicatif | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Service de candidatures | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Composant d'application logique | Classe de normes | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## État du cycle de vie
## Application physique
## Composant
Proposé, en développement, en ligne, progressivement supprimé, retiré.
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Date de mise en ligne initiale
## Date de la première version de
l'application a été/sera mise en production.
## Date de la dernière version
## Date de la dernière version de
l'application a été mise en production.
## Date de la prochaine version
## Date de la prochaine version de
l'application sera mise en production.
## Date de retraite
## Date à laquelle la demande
était/sera à la retraite.
## Caractéristiques de disponibilité
## Degré auquel quelque chose est
disponible pour utilisation.
## Délais de service
## Heures pendant lesquelles le
la demande doit être disponible.
## Caractéristiques de gérabilité
## Capacité à recueillir des informations
sur l'état de quelque chose et le contrôler.
## Caractéristiques de facilité de service
## Capacité à identifier les problèmes et
prendre des mesures correctives, telles que réparer ou mettre à niveau un composant dans un système en cours d'exécution.
## Caractéristiques des performances
## Capacité d'un composant à
exécuter ses tâches dans un délai approprié.

### Tableau 1 (page 31)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Composant d'application physique | Statut du cycle de vie Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de mise hors service Date de mise en œuvre initiale Date de la dernière version Date de la prochaine version Date de mise hors service Caractéristiques de disponibilité Temps de service Caractéristiques de gérabilité Caractéristiques de facilité de maintenance Caractéristiques de performance | Proposé, en développement, en ligne, progressivement supprimé, retiré. Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. Date à laquelle la première version de l'application a été/sera mise en production. Date à laquelle la dernière version de l'application a été mise en production. Date à laquelle la prochaine version de l’application sera mise en production. Date à laquelle la demande a été/sera retirée. Degré selon lequel quelque chose est disponible pour utilisation. Heures pendant lesquelles l'application doit être disponible. Capacité à recueillir des informations sur l’état de quelque chose et à les contrôler. Capacité à identifier les problèmes et à prendre des mesures correctives, comme réparer ou mettre à niveau un composant dans un système en cours d'exécution. Capacité d'un composant à effectuer ses tâches dans un délai approprié. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Caractéristiques de fiabilité
Résistance à l'échec.
## Caractéristiques de récupérabilité
## Possibilité de restaurer un système vers un
état de fonctionnement après une interruption.
## Caractéristiques de localisation
## Capacité d'un système à être trouvé
en cas de besoin.
## Caractéristiques de sécurité
## Capacité d'un système à empêcher
accès non autorisé aux fonctions et aux données.
## Caractéristiques de confidentialité
## Protection des données contre
accès non autorisé.
## Caractéristiques d'intégrité
## Capacité d'un système à assurer
ces données n'ont pas été corrompues.
## Caractéristiques de crédibilité
## Capacité d'un système à assurer
que le service demande ou émane d'une source autorisée.
## Caractéristiques de localisation
## Capacité d'un service à prendre en charge
variantes localisées pour différents groupes de consommateurs. Caractéristiques d'internationalisation Capacité d'un service à prendre en charge les variations internationales dans la logique métier et la représentation des données (telles que le jeu de caractères).
## Caractéristiques d'interopérabilité
## Capacité du service à
interopérer avec différents environnements techniques, à l’intérieur et à l’extérieur de l’organisation.
## Caractéristiques d'évolutivité
## Capacité du service à croître ou
réduire ses performances ou sa capacité de manière appropriée aux exigences (requirements) de l'environnement dans lequel il opère.
## Caractéristiques de portabilité
Des données, des personnes, des applications et des composants.
## Caractéristiques d'extensibilité
## Possibilité d'accepter de nouveaux
fonctionnalité.
## Caractéristiques de capacité
## Capacité souscrite du
prestataire de services pour répondre aux demandes.
## Débit
Capacité de débit requise.
## Période de débit
## Délai nécessaire pour livrer
capacité de débit.
## Croissance
## Taux de croissance futur attendu de
demande de service.

### Tableau 1 (page 32)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Caractéristiques de fiabilité Caractéristiques de récupérabilité Caractéristiques de localisation Caractéristiques de sécurité Caractéristiques de confidentialité Caractéristiques d'intégrité Caractéristiques de crédibilité Caractéristiques de localisation Caractéristiques d'internationalisation Caractéristiques d'interopérabilité Caractéristiques d'évolutivité Caractéristiques de portabilité Caractéristiques d'extensibilité Caractéristiques de capacité Débit Période de débit Croissance | Résistance à l'échec. Possibilité de restaurer un système à un état de fonctionnement après une interruption. Capacité d'un système à être trouvé en cas de besoin. Capacité d'un système à empêcher l'accès non autorisé aux fonctions et aux données. Protection des données contre tout accès non autorisé. Capacité d'un système à garantir que les données n'ont pas été corrompues. Capacité d'un système à garantir que le service demande ou provient d'une source autorisée. Capacité d'un service à prendre en charge des variantes localisées pour différents groupes de consommateurs. Capacité d'un service à prendre en charge les variations internationales de la logique métier et de la représentation des données (telles que le jeu de caractères). Capacité du service à interopérer avec différents environnements techniques, à l'intérieur et à l'extérieur de l'organisation. Capacité du service à accroître ou à réduire ses performances ou sa capacité en fonction des exigences (requirements) de l'environnement dans lequel il opère. Des données, des personnes, des applications et des composants. Capacité à accepter de nouvelles fonctionnalités. Capacité contractuelle du prestataire de services à répondre aux demandes. Capacité de débit requise. Période nécessaire pour fournir la capacité de débit. Taux de croissance futur attendu de la demande de service. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Période de croissance
## Délai nécessaire pour atteindre
le taux de croissance attendu.
## Profil de pointe à court terme m
## Profil à court terme du pic
trafic de services.
## Profil de pointe à long terme
## Profil à long terme du pic
trafic de services.
## Entité de données
## Catégorie
## Les catégories de données suivantes
entité applicable : message, entité stockée en interne.
## Classification de confidentialité
## Niveau de restriction imposé
accès aux données.
##Classification de rétention
## Niveau de rétention à placer
sur les données.
## Classe de normes
## Données logiques
## Composant
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Classe de normes
## Données physiques
## Composant
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Classe de normes
## Technologie logique
## Composant
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.

### Tableau 1 (page 33)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Période de croissance Profil de pointe à court terme Profil de pointe à long terme | Période nécessaire pour atteindre le taux de croissance attendu. Profil à court terme du trafic de pointe. Profil à long terme du trafic de pointe. |
| Entité de données | Catégorie Classification de confidentialité Classification de rétention | Les catégories d'entités de données suivantes s'appliquent : Message, Entité stockée en interne. Niveau de restriction imposé à l'accès aux données. Niveau de conservation à accorder aux données. |
| Composant de données logiques | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Composant de données physiques | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme Date de retrait | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. |
| Composant technologique logique | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de la prochaine révision de la norme | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Catégorie
## Technologie logique
## Les composants sont classés
selon la taxonomie définie (comme le TOGAF
## Modèle de référence technique
(TRM)), adapté pour répondre aux besoins d’une organisation individuelle.
## Classe de normes
## Technologie physique
## Composant
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Date de création standard
Si le produit est une norme, date de création de la norme.
## Date de la dernière révision standard
## Dernière date à laquelle la norme a été
révisé.
## Prochaine date de révision standard
## Prochaine date pour la norme
révisé.
## Date de retraite
Date à laquelle la norme a été/sera retirée.
## Catégorie
## Technologie physique
## Les composants sont classés
selon la taxonomie définie (telle que le TOGAF TRM), adaptée pour répondre aux besoins d'une organisation individuelle.
## Nom du produit
## Nom du produit composant
la composante technologique.
## Nom du module
Nom du module, ou autre sous-produit, constituant le composant technologique.
## Fournisseur
## Fournisseur fournissant la technologie
composant.
##Version
## Version de la fabrication du produit
la composante technologique.
## Service technologique
## Classe de normes
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.

### Tableau 1 (page 34)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Date de retraite Catégorie | Date à laquelle la norme a été/sera retirée. Les composants technologiques logiques sont classés selon la taxonomie définie (telle que le modèle de référence technique (TRM) TOGAF), adaptée pour répondre aux besoins d'une organisation individuelle. |
| Composante de technologie physique | Classe de normes Date de création de la norme Date de la dernière révision de la norme Date de révision de la prochaine norme Date de retrait Catégorie Nom du produit Nom du module Version du fournisseur | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. Si le produit est une norme, date de création de la norme. Date de la dernière révision de la norme. Prochaine date de révision de la norme. Date à laquelle la norme a été/sera retirée. Les composants technologiques physiques sont classés selon la taxonomie définie (telle que le TOGAF TRM), adaptée pour répondre aux besoins d'une organisation individuelle. Nom du produit composant le composant technologique. Nom du module, ou autre sous-produit, constituant le composant technologique. Fournisseur fournissant le composant technologique. Version du produit composant le composant technologique. |
| Service technologique | Classe de normes | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. |

## Attributs du métamodèle

## Métamodèle
## Entité
## Attribut
## Description
## Catégorie
## Les services technologiques sont
catégorisés selon la taxonomie définie (telle que le TOGAF TRM), adaptés pour répondre aux besoins d'une organisation individuelle.
## Capacité commerciale
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Classe de normes de composants technologiques
Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée.
## Plan d'action
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Flux de valeur
## Aucun attribut supplémentaire
## Cette entité métamodèle n'a que
attributs de base.
## Lot de travaux
## Catégorie
## Les catégories de travail suivantes
package s'appliquent : lot de travaux, volet de travail, projet, programme, portefeuille.
## Capacité fournie
## Décrit la contribution de ce
le lot de travaux permet de livrer les capacités y.

## Entité source
## Cible et entité
## Nom
## Acteur
## Acteur
## Se décompose
## Acteur
## Service aux entreprises
## Consomme
## Acteur
## Entité de données
## Fournit ou consomme
## Acteur
## Événement
## Génère
## Acteur
## Événement
## Résout
## Acteur
## Fonction
## Interagit avec
## Acteur
## Fonction
## Effectuer des tâches
## Acteur
## Unité organisationnelle
## Appartient à
## Acteur
## Processus
## Participe à
## Acteur
## Processus
## Déclencheurs
## Acteur
## Rôle
## Effectuer une tâche dans
## Acteur
## Flux de valeur
## Effectuer une tâche dans
## Service d'application
## Service aux entreprises
## Automatise tout ou partie de
## Service d'application
## Entité de données
## Utilisé par
## Service d'application
## Composant d'application logique
## Est réalisé grâce à

### Tableau 1 (page 35)

| Entité métamodèle (metamodel) | Attribut | Descriptif |
| --- | --- | --- |
|  | Catégorie | Les services technologiques sont classés selon la taxonomie définie (telle que le TOGAF TRM), adaptée pour répondre aux besoins d'une organisation individuelle. |
| Capacité commerciale | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Composante technologique | Classe de normes | Non standard, norme proposée, norme provisoire, norme, norme de suppression progressive, norme retirée. |
| Plan d'action | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| flux de valeur (value streams) | Aucun attribut supplémentaire | Cette entité métamodèle (metamodel) n'a que des attributs de base. |
| Lot de travaux | Catégorie Capacité fournie | Les catégories de lots de travaux suivantes s'appliquent : lot de travaux, volet de travail, projet, programme, portefeuille. Décrit la contribution de ce module de travail à la fourniture de capacités. |

### Tableau 2 (page 35)

| Entité source | Cible et Entité | Nom |
| --- | --- | --- |
| Acteur | Acteur | Se décompose |
| Acteur | Services aux entreprises | Consomme |
| Acteur | Entité de données | Fournit ou consomme |
| Acteur | Événement | Génère |
| Acteur | Événement | Résout |
| Acteur | Fonction | Interagit avec |
| Acteur | Fonction | Effectuer ms |
| Acteur | Unité organisationnelle | Appartient à |
| Acteur | Processus | Participe à |
| Acteur | Processus | Déclencheurs |
| Acteur | Rôle | Effectuer la tâche ms dans |
| Acteur | flux de valeur (value streams) | Effectuer une tâche dans |
| Service de candidatures | Services aux entreprises | Automatise tout ou partie de |
| Service de candidatures | Entité de données | Utilisé par |
| Service de candidatures | Composant d'application logique | Est réalisé à travers |

## Relations métamodèles

## Entité source
## Cible et entité
## Nom
## Service d'application
## Service technologique
## Est servi par
## Capacité commerciale
## Informations commerciales
## Utilisations
## Capacité commerciale
## Plan d'action
## Est influencé par
## Capacité commerciale
## Fonction
## Est livré par
## Capacité commerciale
## Unité organisationnelle
## Est utilisé par
## Capacité commerciale
## Processus
## Est opérationnalisé par
## Capacité commerciale
## Flux de valeur
## Active
## Informations commerciales
## Capacité commerciale
## Est utilisé par
## Informations commerciales
## Services aux entreprises
## Utilisé pour dériver
## Informations commerciales
## Plan d'action
## Est influencé par
## Informations commerciales
## Entité de données
## Est réalisé par
## Informations commerciales
## Processus
## Utilisations
## Services aux entreprises
## Acteur
## Est fourni à
## Services aux entreprises
## Service d'application
## Utilisations
## Services aux entreprises
## Informations commerciales
## Est dérivé de
## Services aux entreprises
## Qualité des services aux entreprises
## Rencontre
## Services aux entreprises
## Service aux entreprises
## Consomme
## Services aux entreprises
## Service aux entreprises
## Se décompose
## Services aux entreprises
## Contrat
## Est régi et mesuré par
## Services aux entreprises
## Entité de données
## Est accessible et mis à jour via
## Services aux entreprises
## Événement
## Résout
## Services aux entreprises
## Fonction
## Fournit une interface gouvernée pour
accès
## Services aux entreprises
## Composant technologique logique
## Est implémenté le
## Services aux entreprises
## Unité organisationnelle
## Est détenu et régi par
## Services aux entreprises
## Processus
## Est réalisé par
## Services aux entreprises
## Processus
## Supports
## Capacité
## Lot de travaux
## Est livré par
## Contrat
## Service aux entreprises
Régit, mesures
## Contrat
## Qualité des services
## Rencontre
## Contrôle
## Processus
## Assure le bon fonctionnement de
## Plan d'action
## Capacité commerciale
## Influences
## Plan d'action
## Informations commerciales
## Influences
## Plan d'action
## Fonction
## Influences
## Plan d'action
## Objectif
## réalise
## Plan d'action
## Unité organisationnelle
## Influences
## Plan d'action
## Produit
## Influences
## Plan d'action
## Flux de valeur
## Influences
## Entité de données
## Acteur
## Est fourni ou consommé par
## Entité de données
## Service d'application
## Utilisé par
## Entité de données
## Informations commerciales
## réalise
## Entité de données
## Services aux entreprises
## Est accessible et mis à jour via
## Entité de données
## Entité de données
## Se décompose
## Entité de données
## Entité de données
## Concerne
## Entité de données
## Composant de données logiques
## Réside à l'intérieur

### Tableau 1 (page 36)

| Entité source | Cible et Entité | Nom |
| --- | --- | --- |
| Service de candidatures | Service technologique | Est desservi par |
| Capacité commerciale | Informations commerciales | Utilisations |
| Capacité commerciale | Plan d'action | Est influencé par |
| Capacité commerciale | Fonction | Est livré par |
| Capacité commerciale | Unité organisationnelle | Est utilisé par |
| Capacité commerciale | Processus | Est opérationnalisé par |
| Capacité commerciale | flux de valeur (value streams) | Permet |
| Informations commerciales | Capacité commerciale | Est utilisé par |
| Informations commerciales | Services aux entreprises | Utilisé pour dériver |
| Informations commerciales | Plan d'action | Est influencé par |
| Informations commerciales | Entité de données | Est réalisé par |
| Informations commerciales | Processus | Utilisations |
| Services aux entreprises | Acteur | Est fourni à |
| Services aux entreprises | Service d'application | Utilisations |
| Services aux entreprises | Informations commerciales | Est dérivé de |
| Services aux entreprises | Qualité des services aux entreprises | Rencontre |
| Services aux entreprises | Services aux entreprises | Consomme |
| Services aux entreprises | Services aux entreprises | Se décompose |
| Services aux entreprises | Contrat | Est régi et mesuré par |
| Services aux entreprises | Entité de données | Est accessible et mis à jour via |
| Services aux entreprises | Événement | Résout |
| Services aux entreprises | Fonction | Fournit une interface gouvernée pour accéder |
| Services aux entreprises | Composant technologique logique | Est implémenté le |
| Services aux entreprises | Unité organisationnelle | Est détenu et régi par |
| Services aux entreprises | Processus | Est réalisé par |
| Services aux entreprises | Processus | Supports |
| Capacité | Lot de travaux | Est livré par |
| Contrat | Services aux entreprises | Régit, mesures |
| Contrat | Qualité des services | Rencontre |
| Contrôle | Processus | Assure le bon fonctionnement de |
| Plan d'action | Capacité commerciale | Influences |
| Plan d'action | Informations commerciales | Influences |
| Plan d'action | Fonction | Influences |
| Plan d'action | Objectif | Réalise |
| Plan d'action | Unité organisationnelle | Influences |
| Plan d'action | Produit | Influences |
| Plan d'action | flux de valeur (value streams) | Influences |
| Entité de données | Acteur | Est fourni ou consommé par |
| Entité de données | Service de candidatures | Utilisé par |
| Entité de données | Informations commerciales | Réalise |
| Entité de données | Services aux entreprises | Est accessible et mis à jour via |
| Entité de données | Entité de données | Se décompose |
| Entité de données | Entité de données | Se rapporte à |
| Entité de données | Composant de données logiques | Réside dans |

## Relations métamodèles

## Entité source
## Cible et entité
## Nom
## Pilote
## Pilote
## Se décompose
## Pilote
## Objectif
## Crée
## Pilote
## Unité organisationnelle
## Motive
## Événement
## Acteur
## Est généré par
## Événement
## Acteur
## Est résolu par
## Événement
## Service aux entreprises
## Est résolu par
## Événement
## Processus
## Est généré par
## Événement
## Processus
## Est résolu par
## Fonction
## Acteur
## Supports
## Fonction
## Capacité commerciale
## Livre
## Fonction
## Service aux entreprises
## Est délimité par
## Fonction
## Plan d'action
## Est influencé par
## Fonction
## Fonction
## Communique avec
## Fonction
## Fonction
## Se décompose
## Fonction
## Unité organisationnelle
## Appartient à
## Fonction
## Processus
## Orchestre
## Fonction
## Processus
## Se décompose
## Objectif
## Plan d'action
## Est réalisé par
## Objectif
## Pilote
## Adresses
## Objectif
## Objectif
## Se décompose
## Objectif
## Objectif
## Est rendu spécifique
## Composant d'application logique
## Service d'application
## Outils
## Composant d'application logique
## Composant d'application logique
## Se décompose
## Composant d'application logique
## Composant d'application logique
## Communique avec
## Composant d'application logique
## Composant de données logiques
## Utilisé par
## Composant d'application logique
## Composant technologique logique
## Est servi par
## Composant d'application logique
## Composant d'application physique
## Est réalisé par
## Composant de données logiques
## Entité de données
## Encapsule
## Composant de données logiques
## Composant d'application logique
## Utilisations
## Composant de données logiques
## Composant de données physiques
## Est réalisé par
## Composant technologique logique
## Services aux entreprises
## Fournit une plate-forme pour
## Composant technologique logique
## Composant d'application logique
## Ser ve
## Composant technologique logique
## Composant technologique logique
## Se décompose
## Composant technologique logique
## Composant technologique logique
## Dépend de
## Composant technologique logique
## Composante technologique physique
## Est réalisé par
## Composant technologique logique
## Service technologique
## Fournitures
## Mesure
## Mesure
## Se décompose
## Mesure
## Objectif
## Définit les critères de performance pour
## Objectif
## Objectif
## réalise
## Objectif
## Mesure
## Est suivi
## Objectif
## Objectif
## Se décompose
## Unité organisationnelle
## Acteur
## Contient
## Unité organisationnelle
## Capacité commerciale
## Livre
## Unité organisationnelle
## Services aux entreprises
## Possède et gouverne
## Unité organisationnelle
## Plan d'action
## Participe à

### Tableau 1 (page 37)

| Entité source | Cible et Entité | Nom |
| --- | --- | --- |
| Chauffeur | Chauffeur | Se décompose |
| Chauffeur | Objectif | Crée |
| Chauffeur | Unité organisationnelle | Motiver |
| Événement | Acteur | Est généré par |
| Événement | Acteur | Est résolu par |
| Événement | Services aux entreprises | Est résolu par |
| Événement | Processus | Est généré par |
| Événement | Processus | Est résolu par |
| Fonction | Acteur | Supports |
| Fonction | Capacité commerciale | Livre |
| Fonction | Services aux entreprises | Est délimité par |
| Fonction | Plan d'action | Est influencé par |
| Fonction | Fonction | Communique avec |
| Fonction | Fonction | Se décompose |
| Fonction | Unité organisationnelle | Appartient à |
| Fonction | Processus | Orchestres |
| Fonction | Processus | Se décompose |
| Objectif | Plan d'action | Est réalisé par |
| Objectif | Chauffeur | Adresses |
| Objectif | Objectif | Se décompose |
| Objectif | Objectif | Est rendu spécifique |
| Composant d'application logique | Service de candidatures | Outils |
| Composant d'application logique | Composant d'application logique | Se décompose |
| Composant d'application logique | Composant d'application logique | Communique avec |
| Composant d'application logique | Composant de données logiques | Utilisé par |
| Composant d'application logique | Composant technologique logique | Est desservi par |
| Composant d'application logique | Composant d'application physique | Est réalisé par |
| Composant de données logiques | Entité de données | Encapsule |
| Composant de données logiques | Composant d'application logique | Utilisations |
| Composant de données logiques | Composant de données physiques | Est réalisé par |
| Composant technologique logique | Services aux entreprises | Fournit une plate-forme pour |
| Composant technologique logique | Composant d'application logique | Ser ve |
| Composant technologique logique | Composant technologique logique | Se décompose |
| Composant technologique logique | Composant technologique logique | Dépend de |
| Composant technologique logique | Composante de technologie physique | Est réalisé par |
| Composant technologique logique | Service technologique | Fournitures |
| Mesurer | Mesurer | Se décompose |
| Mesurer | Objectif | Fixe des critères de performance pour |
| Objectif | Objectif | Réalise |
| Objectif | Mesurer | Est suivi par |
| Objectif | Objectif | Se décompose |
| Unité organisationnelle | Acteur | Contient |
| Unité organisationnelle | Capacité commerciale | Livre |
| Unité organisationnelle | Services aux entreprises | Possède et gouverne |
| Unité organisationnelle | Plan d'action | Participe à |

## Relations métamodèles

## Entité source
## Cible et entité
## Nom
## Unité organisationnelle
## Pilote
## Est motivé par
## Unité organisationnelle
## Fonction
## Active
## Unité organisationnelle
## Unité organisationnelle
## Se décompose
## Unité organisationnelle
## Produit
## Livre
## Composant d'application physique
## Composant d'application logique
## réalise
## Composant d'application physique
## Composant d'application physique
## Se décompose
## Composant d'application physique
## Composant d'application physique
## Communique avec
## Composant d'application physique
## Composant de données physiques
## Utilisé par
## Composant d'application physique
## Composante technologique physique
## Est servi par
## Composant de données physiques
## Composant de données logiques
## réalise
## Composant de données physiques
## Composant d'application physique
## Utilisé par
## Composant de données physiques
## Composant de données physiques
## Se décompose
## Composante technologique physique
## Composant technologique logique
## réalise
## Composante technologique physique
## Composant d'application physique
## Ser ve
## Composante technologique physique
## Composante technologique physique
## Se décompose
## Composante technologique physique
## Composante technologique physique
## Dépend de
## Processus
## Acteur
## Est produit par
## Processus
## Acteur
## Supports
## Processus
## Capacité commerciale
## Opérationnalise
## Processus
## Informations commerciales
## Est utilisé par
## Processus
## Service aux entreprises
## Orchestre
## Processus
## Service aux entreprises
## Se décompose
## Processus
## Contrôle
## Est guidé par
## Processus
## Événement
## Génère
## Processus
## Événement
## Résout
## Processus
## Fonction
## Supports
## Processus
## Fonction
## Est réalisé par
## Processus
## Processus
## Se décompose
## Processus
## Processus
Précède, suit
## Processus
## Produit
## Livre
## Processus
## Rôle
## Implique
## Processus
## Rôle
## Est effectué par
## Processus
## Flux de valeur
## Opérationnalise
## Produit
## Plan d'action
## Est produit par
## Produit
## Unité organisationnelle
## Est produit par
## Produit
## Processus
## Est produit par
## Rôle
## Acteur
## Est effectué par
## Rôle
## Processus
## Participe à
## Rôle
## Processus
## Effectuer des tâches
## Rôle
## Rôle
## Se décompose
## Qualité du service
## Contrat
## S'applique à
## Qualité du service
## Services
## S'applique à
## Service technologique
## Service d'application
## Ser ve
## Service technologique
## Composant technologique logique
## Est fourni par
## Flux de valeur
## Acteur
## Implique

### Tableau 1 (page 38)

| Entité source | Cible et Entité | Nom |
| --- | --- | --- |
| Unité organisationnelle | Chauffeur | Est motivé par |
| Unité organisationnelle | Fonction | Permet |
| Unité organisationnelle | Unité organisationnelle | Se décompose |
| Unité organisationnelle | Produit | Livre |
| Composant d'application physique | Composant d'application logique | Réalise |
| Composant d'application physique | Composant d'application physique | Se décompose |
| Composant d'application physique | Composant d'application physique | Communique avec |
| Composant d'application physique | Composant de données physiques | Utilisé par |
| Composant d'application physique | Composante de technologie physique | Est desservi par |
| Composant de données physiques | Composant de données logiques | Réalise |
| Composant de données physiques | Composant d'application physique | Utilisé par |
| Composant de données physiques | Composant de données physiques | Se décompose |
| Composante de technologie physique | Composant technologique logique | Réalise |
| Composante de technologie physique | Composant d'application physique | Ser ve |
| Composante de technologie physique | Composante de technologie physique | Se décompose |
| Composante de technologie physique | Composante de technologie physique | Dépend de |
| Processus | Acteur | Est produit par |
| Processus | Acteur | Supports |
| Processus | Capacité commerciale | Opérationnalise |
| Processus | Informations commerciales | Est utilisé par |
| Processus | Services aux entreprises | Orchestres |
| Processus | Services aux entreprises | Se décompose |
| Processus | Contrôle | Est guidé par |
| Processus | Événement | Génère |
| Processus | Événement | Résout |
| Processus | Fonction | Supports |
| Processus | Fonction | Est réalisé par |
| Processus | Processus | Se décompose |
| Processus | Processus | Précède, suit |
| Processus | Produit | Livre |
| Processus | Rôle | Implique |
| Processus | Rôle | Est effectué par |
| Processus | flux de valeur (value streams) | Opérationnalise |
| Produit | Plan d'action | Est produit par |
| Produit | Unité organisationnelle | Est produit par |
| Produit | Processus | Est produit par |
| Rôle | Acteur | Est effectué par |
| Rôle | Processus | Participe à |
| Rôle | Processus | Effectuer ms |
| Rôle | Rôle | Se décompose |
| Qualité des services | Contrat | S'applique à |
| Qualité des services | Services | S'applique à |
| Service technologique | Service d'application | Ser ve |
| Service technologique | Composant technologique logique | Est fourni par |
| flux de valeur (value streams) | Acteur | Implique |

## Relations métamodèles

## Entité source
## Cible et entité
## Nom
## Flux de valeur
## Acteur
## Est déclenché par
## Flux de valeur
## Capacité commerciale
## Est activé par
## Flux de valeur
## Plan d'action
## Est influencé par
## Flux de valeur
## Processus
## Est opérationnalisé par
## Lot de travaux
## Capacité
## Livre

### Tableau 1 (page 39)

| Entité source | Cible et Entité | Nom |
| --- | --- | --- |
| flux de valeur (value streams) | Acteur | Est déclenché par |
| flux de valeur (value streams) | Capacité commerciale | Est activé par |
| flux de valeur (value streams) | Plan d'action | Est influencé par |
| flux de valeur (value streams) | Processus | Est opérationnalisé par |
| Lot de travaux | Capacité | Livre |
