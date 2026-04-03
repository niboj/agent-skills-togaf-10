# Architecture-Contenu

## Le groupe ouvert

Copyright © 2005-2022, The Open Group

Tous droits réservés.

Aucune partie de cette publication ne peut être reproduite, stockée dans un système de recherche ou transmise, sous quelque forme ou par quelque moyen que ce soit, électronique, mécanique, photocopie, enregistrement ou autre, sans l'autorisation préalable des titulaires des droits d'auteur.

Toute utilisation de cette publication à des fins commerciales est soumise aux termes de la licence commerciale annuelle qui s'y rapporte. Pour plus d’informations, voir www.opengroup.org/legal/licensing.

ISBN : 1-947754-90-4 Numéro du document : C220

Publié par The Open Group, 2005-2022.

Tout commentaire relatif au matériel contenu dans ce document peut être soumis par courrier électronique à :

OGspecs@opengroup.org

ii

### Liens (page 2)

- [http://www.opengroup.org/legal/licensing](http://www.opengroup.org/legal/licensing)

## Contenu

## Chapitre
Introduction.................................................................................................. Vue d'ensemble.................................................................................................................. Cadre de contenu TOGAF et métamodèle (metamodel) d'entreprise (enterprise metamodel)....... Vue d'ensemble.................................................................................................... Cadre de contenu.................................................................................... métamodèle (metamodel) d'entreprise (enterprise metamodel).................................................................................. Le cadre de contenu TOGAF.................................................................. Cadre de contenu et ADM TOGAF.................................................... Le continuum d'entreprise (enterprise continuum).................................................................................... Le référentiel d'architecture (architecture repository)....................................................................

## Chapitre
Cadre de contenu TOGAF et métamodèle (metamodel) d'entreprise (enterprise metamodel).... Vue d'ensemble.................................................................................................. Vision du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF.................................................. Vue d'ensemble du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF.................................... métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF en détail.................................................... Entités du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF.................................................... Attributs du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF.................................................. Relations du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF....................................

## Chapitre
artefacts (artifacts) architecturaux............................................................................ Concepts de base..................................................................................................
## Exemple simple d'un point de vue architectural et
Vue d'architecture......................................................................................... Développement de vues d'architecture dans ADM.................................. Directives générales................................................................................. Processus de création de vues d'architecture.................................................... Vues, outils et langages.................................................................... Vue d'ensemble.................................................................................................... Vues d'architecture et points de vue d'architecture....................................
## Exemple de vues d'architecture et d'architecture
Points de vue............................................................................................................
## Vues d'architecture et points de vue d'architecture dans
Architecture d'entreprise............................................................................................
## Besoin d'un langage commun et interopérable
Outils de description de l'architecture.................................................. Conclusions.............................................................................................. artefacts (artifacts) architecturaux par ADM Phase.................................................... Phase préliminaire.................................................................................... Phase A : Vision de l'architecture.................................................................... Phase B : Architecture d'affaires................................................................. Phase C : Architecture des données....................................................................

iii

## Contenu

Phase C : Architecture d'application............................................................ Phase D : Architecture technologique........................................................ Phase E : Opportunités et solutions.................................................... Gestion des exigences (requirements)....................................................................

## Chapitre
livrables (deliverables) de l'architecture................................................................ Introduction.................................................................................................. Descriptions des livrables (deliverables)........................................................................... Blocs de construction de l'architecture.................................................................. Contrat d'architecture.................................................................................. Document de définition de l'architecture.................................................................. Principes de l'architecture.................................................................................. référentiel d'architecture (architecture repository).................................................................................. Spécification des exigences (requirements) de l'architecture.................................................. Feuille de route de l'architecture.................................................................... Vision de l'architecture.................................................................................. Principes commerciaux, objectifs commerciaux et moteurs d'affaires.................................................................................................... Capacité Évaluation.................................................................................. Demande de changement.................................................................................. Plan de communication............................................................................... Évaluation de la conformité..................................................................... Plan de mise en œuvre et de migration.................................................................... Modèle de gouvernance (governance) de mise en œuvre.................................................... Modèle organisationnel pour l'architecture d'entreprise.................................. Demande de travail d'architecture..................................................... Évaluation de l'impact des exigences (requirements).................................................................... Éléments constitutifs de la solution.................................................................... Énoncé des travaux d'architecture.................................................... Cadre d'architecture sur mesure....................................................................

## Chapitre
Blocs de construction.................................................................................... Vue d'ensemble.................................................................................................. Introduction aux blocs de construction.................................................................. Vue d'ensemble.................................................................................................... Caractéristiques génériques.................................................................................... Blocs de construction de l'architecture.................................................................... Blocs de construction de la solution..................................................................... Blocs de construction et l'ADM.................................................................... Principes de base.................................................................................................... Processus de spécification des blocs de construction dans l'ADM..................................................

## Chapitre
continuum d'entreprise (enterprise continuum)................................................................................. Vue d'ensemble.................................................................................................. continuum d'entreprise (enterprise continuum) et réutilisation de l'architecture....................................... Constituants du continuum d'entreprise (enterprise continuum).................................................. continuum d'entreprise (enterprise continuum) en détail.................................................................. continuum d'architecture (architecture continuum)..................................................................... continuum de solutions (solutions continuum).................................................................................... Le continuum d'entreprise (enterprise continuum) et l'ADM....................................................

iv

## Contenu

Le continuum de l'entreprise et votre organisation.................................. Relations........................................................................................... Votre entreprise...........................................................................................................

## Chapitre
référentiel d'architecture (architecture repository)................................................................. Vue d'ensemble................................................................................................... Paysage architectural.................................................................................. Bibliothèque de référence.................................................................................... Vue d'ensemble.................................................................................................... Bibliothèque de normes..................................................................................... 100 Vue d'ensemble..................................................................................................... 100 Types de normes.................................................................................... 101 Cycle de vie des normes.................................................................................... 101
## Classification des normes dans les normes
Bibliothèque............................................................................................................ 102 Référentiel de gouvernance (governance)............................................................................. 103 Vue d'ensemble.............................................................................................. 103 Contenu du référentiel de gouvernance (governance).................................................... 103 Référentiel des exigences (requirements) d'architecture.................................................... 104 Vue d'ensemble.................................................................................................... 104
## Contenu des exigences d'architecture
Référentiel............................................................................................................ 104 Paysage des solutions................................................................................. 105 Le référentiel d'entreprise.................................................................................... 105 Référentiels externes..................................................................................... 106 Modèles de référence externes..................................................................... 106 Normes externes.................................................................................... 106 Approbations du conseil d'architecture (architecture board).................................................................... 106

Index........................................................................................................................ 107

## Liste des figures

1-1 Relations entre les livrables (deliverables), les artefacts (artifacts) et les blocs de construction................................................................. 1-2 Exemple - Document de définition de l'architecture.................................. 1-3 Cadre de contenu par phase ADM.................................................... 1-4 Présentation du cadre de contenu.................................................................... 2-1 Utilisation du cadre de contenu pour structurer le métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF....................................................... 2-2
## Relations entre les entités de l'entreprise TOGAF
métamodèle (metamodel)........................................................................................................ 3-1 Concepts architecturaux de base............................................................... 3-2
## Exemple de vue d'architecture - The Open Group Business
Domaines........................................................................................................ 3-3 Interactions entre le métamodèle (metamodel), les blocs de construction, les diagrammes et les parties prenantes..................................... 3-4 artefacts (artifacts) associés au métamodèle (metamodel) d'entreprise (enterprise metamodel)....................... 5-1 Phases/étapes clés d'ADM au cours desquelles les blocs de construction évoluent/spécifient.......................................................................

v

## Contenu

6-1 continuum d'entreprise (enterprise continuum)............................................................................ 6-2 continuum d'architecture (architecture continuum).................................................................... 6-3 continuum de solutions (solutions continuum)..................................................................... 6-4
## Relations entre l'architecture et les solutions
Continua............................................................................................................ 7-1 Présentation du référentiel d'architecture (architecture repository).................................................... 7-2 continuum d'architecture (architecture continuum).......................................................................

vi

## Préface

## Le groupe ouvert

L'Open Group est un consortium mondial qui permet d'atteindre des objectifs commerciaux grâce à des normes technologiques. Avec plus de 870 organisations membres, nous avons une composition diversifiée qui couvre tous les secteurs de la communauté technologique : clients, fournisseurs de systèmes et de solutions, fournisseurs d'outils, intégrateurs et consultants, ainsi que universitaires et chercheurs.

La mission de The Open Group est de conduire la création de Boundaryless Information Flow™, réalisée par :

■ Travailler avec les clients pour capturer, comprendre et répondre aux exigences (requirements) actuelles et émergentes, établir des politiques et partager les meilleures pratiques

■Travailler avec les fournisseurs, les consortiums et les organismes de normalisation pour développer un consensus et faciliter l'interopérabilité, pour faire évoluer et intégrer les spécifications et les technologies open source

■Offrir un ensemble complet de services pour améliorer l'efficacité opérationnelle des consortiums

■Développer et exploiter le premier service de certification du secteur et encourager l'achat de produits certifiés

De plus amples informations sur The Open Group sont disponibles sur www.opengroup.org.

L'Open Group publie une large gamme de documentation technique, dont la plupart sont axées sur l'élaboration de normes et de guides, mais qui comprend également des livres blancs, des études techniques, de la documentation sur la certification et les tests, ainsi que des titres commerciaux. Tous les détails et un catalogue sont disponibles sur www.opengroup.org/librar y.

La norme TOGAF®

La norme TOGAF est un cadre ouvert et consensuel de l'industrie pour l'architecture d'entreprise.

Il s’agit d’un cadre fondamental, ce qui signifie qu’il est applicable au développement de tout type d’architecture dans n’importe quel contexte. Ce cadre fondamental est complété par The Open Group TOGAF Librar y,1 un portefeuille étendu et croissant de documents d'orientation, fournissant des conseils pratiques dans l'application du cadre TOGAF dans des contextes spécifiques.

## La documentation TOGAF

La documentation TOGAF est constituée d'un ensemble de documents :

■La norme TOGAF, qui décrit l'approche généralement applicable en matière d'entreprise et d'informatique
##Architecture

■La bibliothèque TOGAF, un por tfolio de matériel d'orientation supplémentaire, qui soutient l'application pratique de l'approche TOGAF

1. La bibliothèque TOGAF (voir www.opengroup.org/togaf-library) est une bibliothèque structurée de ressources qui prennent en charge la norme TOGAF.

vii

### Liens (page 7)

- [http://www.opengroup.org](http://www.opengroup.org)
- [http://www.opengroup.org/library](http://www.opengroup.org/library)
- [http://www.opengroup.org/togaf-library](http://www.opengroup.org/togaf-library)

## Préface

## Ce document

Il s'agit de la norme TOGAF - Contenu de l'architecture.

## Public cible

La norme TOGAF est destinée aux architectes d'entreprise, aux architectes d'affaires, aux architectes informatiques, aux architectes de données, aux architectes de systèmes, aux architectes de solutions et à toute personne responsable de la fonction d'architecture au sein d'une organisation.

## Remerciements

L'Open Group est reconnaissant pour la contribution de nombreuses personnes et organisations au développement de la norme TOGAF. Voir la norme TOGAF - Introduction et concepts de base pour plus de détails.

La figure 3-1 est réimprimée et adaptée de la figure 2 de la norme ISO/IEC/IEEE 42010 : 2011, Ingénierie des systèmes et logiciels - Description de l'architecture, avec l'autorisation de l'IEEE®. Copyright© 2011, par IEEE. L'IEEE décline toute responsabilité résultant du placement et de l'utilisation de la manière décrite.

viii

## Marques déposées

ArchiMate, DirecNet, Making Standards Work, le logo Open O, le logo Open O et Check Cer tification, The Open Group, TOGAF, UNIX, UNIXWARE et le logo Open Brand X sont des marques déposées et un flux d'informations sans frontières, Build with Integrity Buy with Confidence, Commercial Aviation Reference Architecture, Dependability Through Assuredness, Digital Practitioner Body of Knowledge, DPBoK, EMMM, FACE, the FACE le logo, FHIM Profile Builder, le logo FHIM, FPB, Future Airborne Capability Environment, IT4IT, le logo IT4IT, O-AA, O-DEF, O-HERA, O-PAS, Open Agile Architecture, Open FAIR, Open Footprint, Open Process Automation, Open Subsurface Data Universe, Open Trusted Technology Provider, OSDU, Sensor Integration Simplified, SOSA et le logo SOSA sont des marques déposées de The Open Group.

CMMI est une marque déposée du CMMI Institute.

Energistics est une marque déposée d'Energistics aux États-Unis.

IEEE est une marque déposée de l'Institute of Electrical and Electronics Engineers, Inc.

ITIL, MSP et PRINCE2 sont des marques déposées d'AXELOS Limited.

Object Management Group, OMG et UML sont des marques déposées et BPMN, Business Process Modeling Notation et Unified Modeling Language sont des marques déposées d'Object Management Group.

PMBOK est une marque déposée du Project Management Institute, Inc., enregistrée aux États-Unis et dans d'autres pays.

Zachman est une marque déposée de Zachman International, Inc.

L'Open Group reconnaît qu'il peut y avoir d'autres noms de sociétés et produits qui pourraient être couverts par la protection des marques et conseille au lecteur de les vérifier de manière indépendante.

ix

## Documents référencés

Veuillez vous référer à la norme TOGAF - Introduction et concepts de base : Annexe A pour les documents référencés dans la norme TOGAF.

x

Ce chapitre fournit une introduction aux conseils fournis dans la norme TOGAF - Contenu de l'architecture (ce document).

## Aperçu

Les architectes exécutant la méthode de développement d'architecture (ADM) produiront un certain nombre de résultats grâce à leurs efforts, tels que des flux de processus, des exigences (requirements) architecturales, des plans de projet ou des évaluations de conformité de projets. Le Content Framework fournit un modèle structurel pour le contenu architectural qui permet aux principaux produits de travail créés par un architecte d'être définis, structurés et présentés de manière cohérente.

Le cadre de contenu fourni ici est destiné à permettre au cadre TOGAF d'être utilisé comme cadre autonome pour l'architecture au sein d'une entreprise. Cependant, d'autres cadres de contenu existent (tels que le cadre Zachman®) et il est prévu que certaines entreprises choisissent d'utiliser un cadre externe en conjonction avec le cadre TOGAF. Dans ces cas, le cadre de contenu TOGAF fournit une référence utile et un point de départ pour que le contenu TOGAF soit mappé à d'autres cadres de contenu.

L'Architecture Content Framework utilise les trois catégories suivantes pour décrire le type de produit de travail architectural dans le contexte d'utilisation :

■Un livrable (deliverable) est un produit de travail spécifié contractuellement et à son tour formellement examiné, approuvé et signé par les parties prenantes.

Les livrables (deliverables) représentent le résultat des projets et les livrables (deliverables) qui sont dans la documentation seront généralement archivés à la fin d'un projet, ou transférés dans un référentiel d'architecture (architecture repository) en tant que modèle de référence, norme ou instantané du paysage architectural à un moment donné.

■Un artefact (artifact) est un produit d'œuvre architectural qui décrit un aspect de l'architecture

Les artefacts (artifacts) sont généralement classés en catalogues (listes d'objets), matrices (montrant les relations entre les objets) et diagrammes (images d'objets). Les exemples incluent un catalogue d’exigences (requirements), une matrice d’interaction avec les applications et un diagramme de chaîne de valeur. Un livrable (deliverable) architectural peut contenir de nombreux artefacts (artifacts) et ces artefacts (artifacts) constitueront le contenu du référentiel d'architecture (architecture repository).

■Un élément de base représente un composant potentiellement réutilisable des capacités de l'entreprise qui peut être combiné avec d'autres éléments de base pour fournir des architectures et des solutions.

Les éléments constitutifs peuvent être définis à différents niveaux de détail, en fonction du stade de développement de l'architecture atteint. Par exemple, à un stade précoce, un élément de base peut simplement consister en un nom ou une description générale. Ultérieurement, un élément de base peut être décomposé en plusieurs éléments de base et peut être accompagné d'une spécification complète. Les éléments de base peuvent concerner des « architectures » ou des « solutions ».

## Aperçu
##Présentation

- Les éléments de base de l'architecture (ABB) décrivent généralement ce qui est exigé des SBB au niveau
un niveau plus logique ou indépendant du fournisseur ; ces exigences (requirements) peuvent inclure les services à fournir, les ressources de données et les capacités nécessaires. Les ABB incluent des composants logiques métier, applicatifs et technologiques

- Blocs de construction de solutions (SBB)
représentent des composants physiques ou spécifiques au fournisseur qui ont la capacité de réaliser une partie ou la totalité d'un ABB plus logique. Il existe des CFF métiers, applicatifs et technologiques.

Les relations entre les livrables (deliverables), les artefacts (artifacts) et les éléments de base sont illustrées dans la figure 1-1.

© Le Groupe Ouvert

## Livrables d'architecture
## Dépôt d'architecture

## Bâtiment réutilisable
## Blocs

## Artefacts et blocs de construction

## Catalogues

## Catalogues

## Artefacts

## Matrices

## Matrices

## Diagrammes

## Diagrammes

## Quels sont

## Description

## Description

## Blocs de construction

## Blocs de construction

##Architecture
## Livrables
## Autres livrables

Figure 1-1 Relations entre les livrables (deliverables), les artefacts (artifacts) et les éléments de base

Par exemple, un document de définition d'architecture est un livrable (deliverable) qui documente une description d'architecture (architecture description). Ce document contiendra un certain nombre d'artefacts (artifacts) complémentaires qui sont des vues architecturales des éléments de base pertinents pour l'architecture. Par exemple, un diagramme de flux de processus (un artefact (artifact)) peut être créé pour décrire le processus de traitement des appels cible (un élément constitutif). Cet artefact (artifact) peut également décrire d'autres éléments de base, tels que les acteurs impliqués dans le processus (par exemple, un représentant du service client). Un exemple des relations entre les livrables (deliverables), les artefacts (artifacts) et les éléments de base est illustré dans la figure 1-2.

### Tableau 1 (page 12)

| livrables (deliverables) d'architecture artefacts (artifacts) et blocs de construction Catalogues artefacts (artifacts) Matrices Diagrammes décrivant les blocs de construction Autres livrables (deliverables) |  |  | © The Open Group Architecture Repository Blocs de construction réutilisables Catalogues Matrices Diagrammes décrivant les blocs de construction livrables (deliverables) d'architecture |  |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

### Tableau 2 (page 12)

| Autres livrables (deliverables) |  |  |  |
| --- | --- | --- | --- |
|  | Autres livrables (deliverables) |  |  |
|  |  | Autres livrables (deliverables) |  |
|  |  |  |  |

### Tableau 3 (page 12)

| livrables (deliverables) d'architecture |  |  |
| --- | --- | --- |
|  | livrables (deliverables) |  |
|  |  |  |

##Présentation
## Aperçu

livrable (deliverable) : Architecture
## Document de définition

## Les artefacts décrivent les éléments de base

artefact (artifact) :
## Diagramme de flux de processus

## Décrit

## Décrit

Bloc de construction :
## Processus de traitement des appels de base

## Les artefacts décrivent les éléments de base

artefact (artifact) :
## Diagramme de cas d'utilisation

## Décrit

## Décrit

Bloc de construction :
## Représentant du service client

artefact (artifact) :
## Diagramme de cas d'utilisation

## Décrit
## Décrit

Bloc de construction :
## Processus de traitement des appels cibles

## Décrit

artefact (artifact) :
## Diagramme de flux de processus

## Décrit

## Les livrables contiennent des artefacts

© Le Groupe Ouvert

## Figure 1-2 Exemple - Document de définition d'architecture

## Aperçu

Le TOGAF ADM fournit une gestion du cycle de vie pour créer et gérer des architectures au sein d'une entreprise. À chaque phase au sein de l'ADM, une discussion sur les entrées, les sorties et les étapes décrit un certain nombre de produits de travail d'architecture.

Une tâche essentielle lors de l’établissement de la capacité d’architecture d’entreprise spécifique à l’entreprise au cours de la phase préliminaire de l’ADM consiste à définir :

■Un cadre de catégorisation à utiliser pour structurer les descriptions d'architecture, les produits de travail utilisés pour exprimer une architecture et la collection de modèles qui décrivent l'architecture ; c'est ce qu'on appelle le cadre de contenu

■Une compréhension des types d'entités au sein de l'entreprise et des relations entre elles qui doivent être capturées, stockées et analysées afin de créer la description de l'architecture ; ce métamodèle (metamodel) d'entreprise (enterprise metamodel) représente ces informations sous la forme d'un modèle formel

■Les artefacts (artifacts) spécifiques à développer (voir chapitre 4)

Le cadre de contenu choisi est susceptible d'être influencé par :

■Le cadre d'architecture sélectionné comme base pour l'architecture d'entreprise
## Capacité

■L'outil logiciel choisi utilisé pour prendre en charge la capacité d'architecture d'entreprise

### Tableau 1 (page 13)

| Décrit les artefacts (artifacts) décrivent les éléments de base Décrit l'élément de base : Représentant du service client Décrit Décrit | livrable (deliverable) : Document de définition d'architecture artefact (artifact) : Diagramme de flux de processus artefact (artifact) : Diagramme de cas d'utilisation artefact (artifact) : Diagramme de cas d'utilisation artefact (artifact) : Diagramme de flux de processus Les livrables (deliverables) contiennent des artefacts (artifacts) | Les artefacts (artifacts) décrivent les blocs de construction Décrit le bloc de construction : Processus de traitement des appels de base Décrit Décrit le bloc de construction : Processus de traitement des appels cible Décrit © The Open Group |
| --- | --- | --- |

##Présentation

## Cadre de contenu

Le cadre de contenu définit un cadre de catégorisation à utiliser pour structurer la description de l'architecture, le produit de travail utilisé pour exprimer une architecture et la collection de modèles qui décrivent l'architecture.

Le référentiel d'architecture (architecture repository), qui est expliqué dans la section 4.2.5, est structuré pour stocker les artefacts (artifacts) et les produits de travail identifiés dans le cadre de contenu. Le cadre de contenu est un élément du cadre d'architecture spécifique à l'entreprise.

## Métamodèle d'entreprise

La norme TOGAF encourage le développement d'un métamodèle (metamodel) d'entreprise (enterprise metamodel), qui définit les types d'entités devant apparaître dans les modèles qui décrivent l'entreprise, ainsi que les relations entre ces entités.

Un métamodèle (metamodel) d'entreprise (enterprise metamodel) apporte de la valeur de plusieurs manières :

■Il donne aux architectes un ensemble de départ sur les types de choses à étudier et à couvrir dans leurs modèles

■Il fournit une forme de contrôle d'exhaustivité pour tout langage de modélisation d'architecture, ou métamodèle (metamodel) d'architecture, proposé pour une utilisation dans une entreprise.

À savoir, dans quelle mesure gère-t-il les types d'entités dans le métamodèle (metamodel) d'entreprise (enterprise metamodel) et gère-t-il les informations requises les concernant, telles que leurs attributs et leurs relations ?

■Cela peut contribuer à garantir :

- Cohérence

- exhaustivité

- Traçabilité

Notez que la norme TOGAF ne vise pas à contraindre une entreprise :

■Sélection d'artefacts (artifacts)

■Notation de modélisation

La norme TOGAF peut utiliser le langage de modélisation ArchiMate®, Business Process Modeling Notation™ (BPMN™), Unified Modeling Language™ (UML®), la création de diagrammes de relations entre entités, d'organigrammes ou toute autre notation pouvant exprimer certaines idées TOGAF.

Les types d’entités au sein d’une entreprise et les relations entre elles sont spécifiques à chaque entreprise. Le développement d'un métamodèle (metamodel) de haute qualité est un aspect important de l'établissement de la capacité d'architecture d'entreprise.

##Présentation

## Le cadre de contenu TOGAF

Le cadre de contenu TOGAF définit un cadre de catégorisation à utiliser pour structurer la description de l'architecture, les produits de travail utilisés pour exprimer une architecture et la collection de modèles qui décrivent l'architecture.

Il existe de nombreux cadres de contenu alternatifs (par exemple, le cadre de contenu TOGAF, le cadre Zachman, DoDAF, NAF, etc.). La sélection d’un Content Framework est essentielle même si le choix du Content Framework est moins important. Le cadre de contenu final est généralement adapté pour répondre aux besoins spécifiques de l'organisation.

Le cadre de contenu TOGAF est destiné à :

■Fournir un modèle détaillé des produits de travaux architecturaux

■ Assurer la cohérence des résultats créés lors du suivi de l'ADM

■Fournir une liste de contrôle complète des résultats d'architecture qui pourraient être créés

■Réduire le risque de lacunes dans l'ensemble des livrables (deliverables) de l'architecture finale

■Aider une entreprise à imposer des concepts, des termes et des livrables (deliverables) d'architecture standard

Au plus haut niveau, le cadre de contenu TOGAF (voir Figure 1-3) est structuré conformément aux phases de l'ADM.

## Figure 1-3 Cadre de contenu par phase ADM

![Image extraite page 15](../togaf_standard_architecture_content/images/image-001.png)

##Présentation

■ Les modèles de principes d'architecture, de vision, de motivation et d'exigences (requirements) sont destinés à capturer le contexte environnant des modèles d'architecture formels, y compris les principes généraux d'architecture, le contexte stratégique qui sert d'entrée à la modélisation de l'architecture et les exigences (requirements) générées à partir de l'architecture.

Les aspects pertinents du contexte commercial qui ont donné lieu aux travaux de demande d'architecture sont généralement étudiés, affinés, validés et enregistrés dans les phases préliminaire et de vision architecturale.

■ L'architecture d'entreprise capture les modèles d'architecture de l'entreprise, en examinant spécifiquement les facteurs qui motivent l'entreprise, sa structure et ses capacités.

■Les modèles d'architecture des systèmes d'information capturent les modèles d'architecture des systèmes informatiques, en examinant les applications et les données conformément aux phases TOGAF ADM

■Les modèles d'architecture technologique capturent les actifs technologiques utilisés pour mettre en œuvre et réaliser des solutions de systèmes d'information.

■Les modèles de réalisation/transformation de l'architecture capturent des feuilles de route de changement montrant la transition entre les états de l'architecture et les déclarations contraignantes qui sont utilisées pour diriger et gouverner une mise en œuvre de l'architecture.

■Les modèles de gestion du changement architectural capturent les événements de gestion de la réalisation de la valeur, internes et externes, qui ont un impact sur l'architecture d'entreprise et la génération d'exigences (requirements) d'action.

##Présentation

## Figure 1-4 Présentation du cadre de contenu

## Content Framework et TOGAF ADM

Le TOGAF ADM décrit le processus de passage d'un état de référence de l'entreprise à un état cible de l'entreprise. Le SMA répondra à un besoin opérationnel grâce à un processus de vision, de définition de l’architecture, de planification de la transformation et de gouvernance (governance) de l’architecture. À chaque étape de ce processus, l’ADM a besoin d’informations comme entrées et créera des sorties à la suite de l’exécution d’un certain nombre d’étapes. Le Content Framework fournit une structure sous-jacente à l'ADM qui définit les entrées et les sorties plus en détail et place chaque livrable (deliverable) dans le contexte de la vue architecturale holistique de l'entreprise.

Le cadre de contenu doit donc être utilisé comme compagnon de l'ADM. L'ADM décrit ce qui doit être fait pour créer une architecture et le Content Framework décrit à quoi devrait ressembler l'architecture une fois réalisée.

![Image extraite page 17](../togaf_standard_architecture_content/images/image-002.png)

## Le continuum de l'entreprise
##Présentation

## Le continuum de l'entreprise

Il est généralement impossible de créer une architecture unifiée unique qui réponde à toutes les exigences (requirements) de toutes les parties prenantes à tout moment. Par conséquent, l’architecte d’entreprise devra s’occuper non seulement d’une seule architecture d’entreprise, mais aussi de nombreuses architectures d’entreprise associées.

Chaque architecture peut avoir un objectif différent et les architectures peuvent être liées les unes aux autres. Délimiter efficacement la portée d'une architecture est donc un facteur critique de réussite (CSF) pour permettre aux architectes de décomposer un espace de problèmes complexe en composants gérables qui peuvent être traités individuellement.

L'Enterprise Continuum fournit une vue du référentiel d'architecture (architecture repository) qui montre l'évolution de ces architectures connexes du générique au spécifique, de l'abstrait au concret et du logique au physique.

Le chapitre 6 traite du continuum d'entreprise (enterprise continuum) ; y compris le continuum d'architecture (architecture continuum) et le continuum de solutions (solutions continuum).

## Le référentiel d'architecture

L’exploitation d’une capacité d’architecture mature au sein d’une grande entreprise crée un énorme volume de production architecturale. La gestion et l'exploitation efficaces de ces produits de travaux architecturaux nécessitent une taxonomie formelle pour différents types d'actifs architecturaux ainsi que des processus et des outils dédiés au stockage de contenu architectural.

Le chapitre 7 fournit un cadre structurel pour un référentiel d'architecture (architecture repository) qui permet à une entreprise de distinguer les différents types d'actifs architecturaux qui existent à différents niveaux d'abstraction dans l'organisation.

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

Ce chapitre aborde les concepts entourant les artefacts (artifacts) d'architecture, puis décrit les artefacts (artifacts) qu'il est recommandé de créer pour chaque phase au sein d'ADM.

##Concepts de base

Les artefacts (artifacts) architecturaux sont créés afin de décrire un système, une solution ou un état de l'entreprise. Les concepts abordés dans cette section ont été adaptés de définitions plus formelles contenues dans les normes ISO/IEC/IEEE 42010 : 2011 et ISO/IEC/IEEE 15288 : 2015. Ils sont illustrés dans la Figure 3-1.

L'« environnement » d'un système est le contexte qui détermine le cadre et les circonstances de toutes les influences sur un système. L’environnement d’un système comprend les influences développementales, technologiques, commerciales, opérationnelles, organisationnelles, politiques, économiques, juridiques, réglementaires, écologiques et sociales.

Un « système » est une combinaison d'éléments en interaction organisés pour atteindre un ou plusieurs objectifs déclarés.

L'« architecture » d'un système est constituée des concepts ou propriétés fondamentaux d'un système dans son environnement, incarnés dans ses éléments, ses relations et dans les principes de sa conception et de son évolution.

Une « description architecturale » est un produit de travail utilisé pour exprimer une architecture ; une collection de vues et de modèles d'architecture qui documentent ensemble l'architecture.

Les « parties prenantes » sont des individus, des équipes, des organisations ou des catégories de ceux-ci, ayant un intérêt dans un système.

Les « préoccupations » sont des intérêts dans un système pertinents pour une ou plusieurs de ses parties prenantes. Les préoccupations peuvent porter sur n'importe quel aspect du fonctionnement, du développement ou de l'exploitation du système, y compris des considérations telles que les performances, la fiabilité, la sécurité, la distribution et l'évolutivité, et peuvent déterminer l'acceptabilité du système.

Une « vue architecturale » est une représentation d'un système du point de vue d'un ensemble de préoccupations connexes. Il se compose d'un ou plusieurs modèles d'architecture du système.

Un « modèle d'architecture » est une représentation d'un sujet d'intérêt. Un modèle fournit une représentation à plus petite échelle, simplifiée et/ou abstraite du sujet.

En capturant ou en représentant la conception d'une architecture système, l'architecte créera généralement un ou plusieurs modèles d'architecture, éventuellement en utilisant différents outils. Une vue d'architecture comprendra des parties sélectionnées d'un ou plusieurs modèles, choisies de manière à démontrer à une partie prenante ou à un groupe de parties prenantes particulier que leurs préoccupations sont prises en compte de manière adéquate dans la conception de l'architecture du système.

##Concepts de base
## Objets architecturaux

## Système-de-
## Intérêt

expositions

##Architecture



exprime

a des intérêts dans

1..*

##Architecture
## Description

identifie

## Partie prenante

1..*

1..*

a

1..*

1..*

## Préoccupation

1..*

1..*

cadres

1..*

1..*

1..*

1..*

##Architecture
## Point de vue

##Architecture
## Vue

gouverne



1..* 1..*

1..*

1..*

##Architecture
## Modèle

gouverne

## Type de modèle

1..*

## Figure 3-1 Concepts architecturaux de base

Un « point de vue architectural » est une spécification des conventions pour un type particulier de point de vue architectural. Cela peut également être appelé définition ou schéma pour ce type de vue architecturale. Il établit les conventions pour construire, interpréter et utiliser une vue architecturale pour répondre à une préoccupation spécifique (ou à un ensemble de préoccupations) concernant un système d'intérêt.

Un « Model Kind » établit des conventions pour un type de modélisation.

Un point de vue d'architecture fait référence à un ou plusieurs types de modèles ; une vue d'architecture intègre un ou plusieurs modèles.

Une « bibliothèque de points de vue » est une collection de spécifications de points de vue architecturaux contenues dans la partie Bibliothèque de référence du référentiel d'architecture (architecture repository).

■Une vue d'architecture est ce que vous voyez ; un point de vue architectural est l'endroit d'où vous regardez - le point de vue ou la perspective qui détermine ce que vous voyez

## Objets architecturaux
##Concepts de base

■Les points de vue architecturaux sont génériques et peuvent être stockés dans des bibliothèques pour être réutilisés ; une vue d'architecture est toujours spécifique à l'architecture pour laquelle elle est créée

■Chaque vue d'architecture est associée à un point de vue d'architecture qui la décrit, au moins implicitement.

ISO/IEC/IEEE 42010 : 2011 encourage les architectes à définir explicitement les points de vue de l'architecture. Faire cette distinction entre le contenu et le schéma d'une vue peut sembler au premier abord être une surcharge inutile, mais cela fournit un mécanisme permettant de réutiliser les points de vue de l'architecture dans différentes architectures.

En résumé, les vues d’architecture sont donc des représentations de l’architecture globale en termes significatifs pour les parties prenantes. Ils permettent à l'architecture d'être communiquée et comprise par les parties prenantes, afin qu'elles puissent vérifier que le système répondra à leurs préoccupations.

Les préoccupations sont souvent liées aux exigences (requirements). Une préoccupation peut être un type d’exigence (requirement) générale, telle que la disponibilité. Elle peut conduire à la définition de plusieurs exigences (requirements) particulières. Il peut s'agir d'un intérêt lié à un objectif d'une partie prenante. L'identification des préoccupations permet de garantir que les intérêts des parties prenantes sont pris en compte et que les exigences (requirements) sont identifiées. Associer les préoccupations aux types d'artefacts (artifacts) généraux aide les architectes à sélectionner et à développer des artefacts (artifacts) particuliers à présenter aux parties prenantes.

Exemple simple d'un point de vue architectural et d'une vue architecturale

Pour de nombreuses architectures, un point de vue architectural utile est celui des domaines métier, qui peut être illustré par un exemple tiré de The Open Group lui-même.

Le point de vue architecture est spécifié comme suit :

##Architecture
## Élément de point de vue
## Description
## Parties prenantes
Directoire, Directeur Général
## Préoccupations
Affichez les relations de haut niveau entre les sites géographiques et les fonctions commerciales aux États-Unis et au Royaume-Uni.
## Technique de modélisation
Diagramme de boîtes imbriquées. Boîtes extérieures = emplacements ; boîtes intérieures = fonctions commerciales. Sémantique de l'imbrication = fonctions exécutées dans les emplacements.

La vue architecturale correspondante de The Open Group (en 2017) est illustrée à la figure 3-2.

### Tableau 1 (page 43)

| Élément de point de vue architectural | Descriptif |
| --- | --- |
| Parties prenantes | Directoire, Directeur Général |
| Préoccupations | Affichez les relations de haut niveau entre les sites géographiques et les fonctions commerciales aux États-Unis et au Royaume-Uni. |
| Technique de modélisation | Diagramme de boîtes imbriquées. Boîtes extérieures = emplacements ; boîtes intérieures = fonctions commerciales. Sémantique de l'imbrication = fonctions exécutées dans les emplacements. |

##Concepts de base
## Objets architecturaux

Figure 3-2 Exemple de vue d'architecture - Les domaines métier du groupe ouvert

## Développement de vues d'architecture dans ADM

## Directives générales

Le choix des vues architecturales particulières à développer est l’une des décisions clés que l’architecte doit prendre.

L'architecte a la responsabilité de garantir l'exhaustivité (l'adéquation à l'usage) de l'architecture, en termes de réponse adéquate à toutes les préoccupations pertinentes de ses parties prenantes ; et l'intégrité de l'architecture, en termes de connexion de tous les différents points de vue les uns aux autres, de réconciliation de manière satisfaisante des préoccupations contradictoires des différentes parties prenantes et de démonstration des compromis effectués ce faisant (entre sécurité et performance, par exemple).

Le choix doit être limité par des considérations pratiques et par le principe d’adéquation à l’objectif (c’est-à-dire que l’architecture doit être développée uniquement jusqu’au point où elle est adaptée à l’objectif, et non réitérée à l’infini comme un exercice académique).

Comme expliqué dans la norme TOGAF - Méthode de développement d'architecture, le développement de vues d'architecture est un processus itératif. La progression typique va du métier à la technologie, en utilisant une technique telle que les scénarios commerciaux (voir le Guide de la série TOGAF® : Business

![Image extraite page 44](../togaf_standard_architecture_content/images/image-004.jpeg)

## Objets architecturaux
## Développement de vues d'architecture dans ADM

Scénarios ios) pour identifier correctement toutes les préoccupations pertinentes ; et depuis une vue d'ensemble de haut niveau jusqu'à des détails de niveau inférieur, en se référant continuellement aux préoccupations et aux exigences (requirements) des parties prenantes tout au long du processus.

De plus, chacune de ces progressions doit être réalisée pour deux environnements distincts : l'environnement existant (appelé référence dans l'ADM) et l'environnement cible. L'architecte doit développer des vues architecturales pertinentes de l'architecture de base et de l'architecture cible. Cela fournit le contexte de l'analyse des écarts à la fin des phases B, C et D de l'ADM, qui établit les éléments de l'architecture de base à reporter et les éléments à ajouter, supprimer ou remplacer.

L'ensemble de ce processus est expliqué dans la norme TOGAF - Techniques ADM.

## Processus de création de vues d'architecture

Comme mentionné ci-dessus, le cadre TOGAF encourage mais n'impose pas l'utilisation de la norme ISO/IEC/IEEE 42010 : 2011. La description suivante couvre donc à la fois la situation dans laquelle la norme ISO/IEC/IEEE 42010 : 2011 a été adoptée et celle où elle ne l'a pas été.

La norme ISO/IEC/IEEE 42010 : 2011 elle-même ne nécessite aucun processus spécifique pour développer des points de vue architecturaux ou créer des vues à partir de ceux-ci. Lorsque la norme ISO/IEC/IEEE 42010 : 2011 a été adoptée et est devenue une pratique bien établie au sein d'une organisation, il sera souvent possible de créer les vues requises pour une architecture particulière en suivant ces étapes :

1. Référez-vous à une bibliothèque existante de points de vue sur l'architecture

2. Sélectionnez les points de vue de l'architecture appropriés (en fonction des parties prenantes et des préoccupations
qui doivent être couverts par des vues)

3. Générez des vues du système en utilisant les points de vue d'architecture sélectionnés comme modèles

Cette approche devrait apporter les avantages suivants :

■Moins de travail pour les architectes (car les points de vue architecturaux sont déjà définis et donc les vues peuvent être créées plus rapidement)

■Meilleure lisibilité pour les parties prenantes (car les points de vue de l'architecture sont déjà familiers)

■Une plus grande confiance dans la validité des points de vue (car leurs points de vue sur l'architecture ont un historique connu)

Cependant, des situations peuvent toujours survenir dans lesquelles une vue d'architecture est nécessaire pour laquelle aucun point de vue d'architecture approprié n'a été prédéfini. Bien entendu, c'est également le cas lorsqu'une organisation n'a pas encore intégré la norme ISO/IEC/IEEE 42010 : 2011 dans sa pratique en matière d'architecture et établi une bibliothèque de points de vue sur l'architecture.

Dans chaque cas, l'architecte peut choisir de développer un nouveau point de vue architectural qui couvrira le besoin exceptionnel, puis de générer une vue architecturale à partir de celui-ci. (Il s'agit d'une pratique recommandée par ISO/IEC/IEEE 42010 : 2011.) Alternativement, une approche plus pragmatique peut être tout aussi efficace : l'architecte peut créer une vue d'architecture ad hoc pour un système spécifique et déterminer ultérieurement si une forme généralisée du point de vue d'architecture implicite doit être définie explicitement et enregistrée dans une bibliothèque, afin de pouvoir être réutilisée. (C’est une façon d’établir dans un premier temps une bibliothèque de points de vue sur l’architecture.)

Quel que soit le contexte, l'architecte doit être conscient que chaque vue architecturale a une

## Développement de vues d'architecture dans ADM
## Objets architecturaux

point de vue de l'architecture, au moins implicitement, et que définir le point de vue de l'architecture de manière systématique (comme le recommande la norme ISO/IEC/IEEE 42010 : 2011) aidera à évaluer son efficacité ; c'est-à-dire, le point de vue de l'architecture couvre-t-il les préoccupations pertinentes des parties prenantes ?

Vues, outils et langues

Le besoin de vues d'architecture et le processus de développement de celles-ci à la suite de l'ADM sont expliqués ci-dessus. Cette section décrit les relations entre les vues d'architecture, les outils utilisés pour les développer et les analyser, ainsi qu'un langage standard permettant l'interopérabilité entre les outils.

## Aperçu

Afin d'atteindre les objectifs d'exhaustivité et d'intégrité d'une architecture, les vues d'architecture sont généralement développées, visualisées, communiquées et gérées à l'aide d'un outil.

Dans l’état actuel du marché, différents outils doivent normalement être utilisés pour développer et analyser différentes vues de l’architecture. Il est hautement souhaitable qu'une description d'architecture (architecture description) soit codée dans un langage standard, pour permettre une approche standard de la description de la sémantique de l'architecture et de sa réutilisation entre différents outils.

Un point de vue d'architecture est également normalement développé, visualisé, communiqué et géré à l'aide d'un outil, et il est également hautement souhaitable que des points de vue d'architecture standard (c'est-à-dire des modèles ou des schémas) soient développés, afin que différents outils traitant des mêmes vues puissent interopérer, que les éléments fondamentaux d'une architecture puissent être réutilisés et que la description de l'architecture puisse être partagée entre les outils.

Les questions relatives à l'évaluation des outils pour le travail d'architecture sont discutées en détail dans la norme TOGAF - Méthode de développement d'architecture.

## Vues d'architecture et points de vue d'architecture

## Exemple de vues d'architecture et de points de vue d'architecture

Pour illustrer les concepts de vues architecturales et de points de vue architecturaux, prenons l'exemple d'un système aéroportuaire très simple avec deux parties prenantes différentes : le pilote et le contrôleur aérien.

Une vue d'architecture peut être développée à partir du point de vue architectural du pilote, qui répond aux préoccupations du pilote. De même, une autre vision de l'architecture peut être développée du point de vue de l'architecture du contrôleur aérien. Aucune des deux vues de l'architecture ne décrit complètement le système dans son intégralité, car le point de vue architectural de chaque partie prenante contraint (et réduit) la façon dont chacun perçoit le système dans son ensemble.

Le point de vue architectural du pilote comprend certaines préoccupations qui ne sont pas pertinentes pour le contrôleur, telles que les passagers et le carburant, tandis que le point de vue architectural du contrôleur comprend certaines préoccupations non pertinentes pour le pilote, comme les autres avions.
## Il y a aussi
des éléments partagés entre les deux points de vue de l'architecture, tels que le modèle de communication entre le pilote et le contrôleur, et les informations vitales sur l'avion lui-même.

Un point de vue architectural est un modèle (ou une description) des informations contenues dans une vue. Dans

## Objets architecturaux
## Vues d'architecture et points de vue d'architecture

Dans notre exemple, un point de vue de l'architecture est la description de la façon dont le pilote voit le système, et l'autre point de vue de l'architecture est la façon dont le contrôleur voit le système.

Les pilotes décrivent le système de leur point de vue, en utilisant un modèle de leur position et de leur vecteur vers ou loin de la piste. Tous les pilotes utilisent ce modèle, et celui-ci utilise un langage spécifique qui est utilisé pour capturer les informations et alimenter le modèle.

Les contrôleurs décrivent le système différemment, en utilisant un modèle de l'espace aérien ainsi que les emplacements et les vecteurs des aéronefs dans l'espace aérien. Encore une fois, tous les contrôleurs utilisent un langage commun dérivé du modèle commun afin de capturer et de communiquer des informations pertinentes pour leur point de vue architectural.

Heureusement, lorsque les contrôleurs discutent avec les pilotes, ils utilisent un langage de communication commun. (En d’autres termes, les modèles représentant leurs points de vue architecturaux individuels se croisent partiellement.) Une partie de ce langage commun concerne la localisation et les vecteurs des aéronefs et est essentielle à la sécurité.

Ainsi, chaque point de vue architectural est essentiellement un modèle abstrait de la façon dont toutes les parties prenantes d’un type particulier – tous les pilotes ou tous les contrôleurs – perçoivent le système aéroportuaire.

Des outils existent pour aider les acteurs, notamment lorsqu'ils interagissent avec des modèles complexes tels que le modèle d'un espace aérien ou le modèle de vol aérien.

L'interface avec l'utilisateur humain d'un outil est généralement proche du modèle et du langage associés au point de vue de l'architecture. Les outils uniques du pilote sont les indicateurs de carburant, d’altitude, de vitesse et de localisation. L'outil principal du contrôleur est le radar. L'outil commun est une radio.

Pour résumer l'exemple ci-dessus, nous pouvons voir qu'une vue architecturale peut sous-définir le système du point de vue de la partie prenante, comme le pilote par rapport au contrôleur. Ce sous-ensemble peut être décrit par un modèle abstrait appelé point de vue architectural, tel qu'un modèle de vol aérien par rapport à un modèle d'espace aérien. Cette description de la vue architecture est documentée dans un langage partiellement spécialisé, tel que « langage pilote » versus « langage contrôleur ». Des outils sont utilisés pour assister les parties prenantes, et ils s'interfacent les uns avec les autres en termes de langage dérivé du point de vue de l'architecture (« langage-pilote » versus « langage-contrôleur »).

Lorsque les acteurs utilisent des outils communs, comme le contact radio entre pilote et contrôleur, un langage commun est essentiel.

## Vues d'architecture et points de vue d'architecture dans l'architecture d'entreprise

Mappons maintenant cet exemple à l’architecture d’entreprise. Considérons deux parties prenantes dans un nouveau petit système informatique : les utilisateurs et les développeurs.

Les utilisateurs du système ont un point de vue architectural qui reflète leurs préoccupations lorsqu'ils interagissent avec le système, et les développeurs du système ont un point de vue architectural différent. Il est peu probable que les vues d'architecture développées pour répondre à l'un ou l'autre des deux points de vue de l'architecture décrivent de manière exhaustive l'ensemble du système, car chaque perspective réduit la façon dont chacun voit le système.

Le point de vue de l'architecture de l'utilisateur comprend toutes les manières dont l'utilisateur interagit avec le système, sans voir aucun détail tel que les applications ou les systèmes de gestion de bases de données (SGBD).

Le point de vue de l'architecture du développeur est celui de la productivité et des outils, et n'inclut pas des éléments tels que les données réelles en direct et les connexions avec les consommateurs.

Cependant, certaines choses sont partagées, comme les descriptions des processus qui sont

## Vues d'architecture et points de vue d'architecture
## Objets architecturaux

activé par le système et/ou les protocoles de communication mis en place pour que les utilisateurs puissent communiquer les problèmes directement au développement.

Dans cet exemple, un point de vue de l'architecture est la description de la façon dont l'utilisateur voit le système, et l'autre point de vue de l'architecture est la façon dont le développeur voit le système. Les utilisateurs décrivent le système de leur point de vue, en utilisant un modèle de disponibilité, de temps de réponse et d'accès à l'information. Tous les utilisateurs du système utilisent ce modèle, et le modèle a un langage spécifique.

Les développeurs décrivent le système différemment des utilisateurs, en utilisant un modèle de logiciel connecté à du matériel distribué sur un réseau, etc. Cependant, il existe de nombreux types de développeurs (base de données, sécurité, etc.) du système, et ils n'ont pas de langage commun dérivé du modèle.

Nécessité d'un langage commun et d'outils interopérables pour l'architecture
## Description

Des outils existent aussi bien pour les utilisateurs que pour les développeurs. Des outils tels que l'aide en ligne sont spécialement destinés aux utilisateurs et tentent d'utiliser la langue de l'utilisateur. De nombreux outils différents existent pour différents types de développeurs, mais ils souffrent de l'absence d'un langage commun nécessaire pour rassembler le système. Il est difficile, voire impossible, dans l’état actuel du marché des outils, de faire interagir un outil avec un autre.

Les questions relatives à l'évaluation des outils pour le travail d'architecture sont discutées en détail dans la norme TOGAF - Méthode de développement d'architecture.

## Conclusion

Cette section tente de traiter les points de vue de manière structurée, mais il ne s'agit en aucun cas d'un traité complet sur les points de vue.

En général, le cadre TOGAF englobe les concepts et définitions présentés dans la norme ISO/IEC/IEEE 42010 : 2011, en particulier les concepts qui aident à guider le développement d'une vue d'architecture et à rendre la vue d'architecture exploitable. Ces concepts peuvent être résumés comme suit :

■Sélection d'une partie prenante clé

■ Comprendre leurs préoccupations et généraliser/documenter ces préoccupations

■Comprendre comment modéliser et traiter ces préoccupations

## Objets architecturaux
## Conclusion

## Artefacts architecturaux par phase ADM

Concept de catalogue, de matrice et de diagramme

Le métamodèle (metamodel) d'entreprise (enterprise metamodel) est utilisé comme technique pour structurer les informations architecturales de manière ordonnée afin qu'elles puissent être traitées pour répondre aux besoins des parties prenantes. La majorité des acteurs de l'architecture n'ont pas réellement besoin de savoir ce qu'est le métamodèle (metamodel) d'architecture et ne se préoccupent que de questions spécifiques, telles que « quelle fonctionnalité cette application prend en charge ? », « quels processus seront impactés par ce projet ? », etc. Afin de répondre aux besoins de ces acteurs, les concepts TOGAF de blocs de construction, de catalogues, de matrices et de diagrammes sont utilisés.

Les blocs de construction sont des entités d'un type particulier au sein du métamodèle (par exemple, un service commercial appelé « Bon de commande »). Les blocs de construction transportent des métadonnées selon le métamodèle (metamodel), qui prend en charge les requêtes et l'analyse. Par exemple, les services métiers disposent d'un attribut de métadonnées pour le propriétaire, qui permet à une partie prenante d'interroger tous les services métiers appartenant à une organisation particulière. Les blocs de construction peuvent également inclure des entités dépendantes ou contenues en fonction du contexte de l'architecture (par exemple, un service métier appelé « Bon de commande » peut implicitement inclure un certain nombre de processus, d'entités de données, de composants d'application, etc.).

Les catalogues sont des listes d'éléments constitutifs d'un type spécifique, ou de types associés, utilisés à des fins de gouvernance (governance) ou de référence (par exemple, un organigramme montrant les emplacements et les acteurs). Comme pour les blocs de construction, les catalogues contiennent des métadonnées selon le métamodèle (metamodel), qui prend en charge les requêtes et l'analyse.

Les matrices sont des grilles qui montrent les relations entre deux ou plusieurs entités de modèle. Les matrices sont utilisées pour représenter des relations basées sur des listes plutôt que sur des graphiques (par exemple, une matrice CRUD montrant quelles applications créent, lisent, mettent à jour et suppriment un type particulier de données est difficile à représenter visuellement).

Les diagrammes sont des rendus du contenu architectural dans un format graphique pour permettre aux parties prenantes de récupérer les informations requises. Les diagrammes peuvent également être utilisés comme technique pour alimenter graphiquement le contenu de l’architecture ou pour vérifier l’exhaustivité des informations collectées. Le TOGAF Content Framework définit un ensemble de diagrammes d'architecture à créer (par exemple, un organigramme). Chacun de ces diagrammes peut être créé plusieurs fois pour une architecture avec un style ou une couverture de contenu différent afin de répondre aux préoccupations des parties prenantes.

Les blocs de construction, les catalogues, les matrices et les diagrammes sont tous des concepts bien pris en charge par les principaux outils d'architecture d'entreprise. Dans les environnements où des outils sont utilisés pour modéliser l'architecture, ces outils prennent généralement en charge des mécanismes permettant de rechercher, filtrer et interroger le référentiel d'architecture (architecture repository).

L'interrogation à la demande du référentiel d'architecture (comme l'exemple de propriété de service métier mentionné ci-dessus) peut être utilisée pour générer des catalogues, des matrices et des diagrammes ad hoc de l'architecture. Ce type de requête devant par nature être flexible, il n'est donc ni restreint ni défini au sein du métamodèle (metamodel) d'entreprise (enterprise metamodel).

Les interactions entre le métamodèle (metamodel), les éléments de base, les diagrammes et les parties prenantes sont illustrées dans la figure 3-3. La figure 3-4 montre les artefacts (artifacts) associés au métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

Figure 3-3 Interactions entre le métamodèle (metamodel), les éléments de base, les diagrammes et les parties prenantes

![Image extraite page 50](../togaf_standard_architecture_content/images/image-005.jpeg)

## Objets architecturaux
## Artefacts architecturaux par phase ADM

Figure 3-4 artefacts (artifacts) associés au métamodèle (metamodel) d'entreprise (enterprise metamodel)

Les artefacts (artifacts) recommandés pour la production dans chaque phase ADM sont les suivants.

## Phase préliminaire

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés au cours de la phase préliminaire, comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue de principes

Le catalogue des principes capture les principes des principes commerciaux et d'architecture qui décrivent à quoi devrait ressembler une « bonne » solution ou architecture. Les principes sont utilisés pour évaluer et convenir d’un résultat pour les points de décision d’architecture. Les principes sont également utilisés comme outil pour aider à la gouvernance (governance) architecturale des initiatives de changement.

Le catalogue Principes contient les entités de métamodèle (metamodel) suivantes :

■Principe

![Image extraite page 51](../togaf_standard_architecture_content/images/image-006.png)

## Artefacts architecturaux par phase ADM
## Objets architecturaux

Phase A : Vision architecturale

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase A (Vision de l'architecture) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue des parties prenantes

L'objectif du catalogue des parties prenantes est d'identifier les parties prenantes à l'engagement d'architecture, leur influence sur l'engagement et leurs questions, problèmes ou préoccupations clés qui doivent être abordées par le cadre d'architecture.

Comprendre les parties prenantes et leurs exigences (requirements) permet à un architecte de concentrer ses efforts dans les domaines qui répondent aux besoins des parties prenantes (voir la norme TOGAF - Techniques ADM).

En raison de la nature potentiellement sensible des informations cartographiques des parties prenantes et du fait que la phase de vision de l'architecture est destinée à être menée à l'aide de techniques de modélisation informelles, aucune entité de métamodèle (metamodel) spécifique ne sera utilisée pour générer un catalogue des parties prenantes.

## Diagramme de la chaîne de valeur

Un diagramme de chaîne de valeur fournit une vue d’orientation de haut niveau d’une entreprise et de la manière dont elle interagit avec le monde extérieur. Contrairement à la carte organisationnelle plus formelle développée dans le cadre de la phase B (Architecture d'entreprise), le diagramme de chaîne de valeur se concentre sur l'impact de la présentation.

L'objectif de ce diagramme est d'intégrer et d'aligner rapidement les parties prenantes pour une initiative de changement particulière, afin que tous les participants comprennent le contexte fonctionnel et organisationnel de haut niveau de l'engagement d'architecture.

## Diagramme conceptuel de la solution

Un diagramme de concept de solution fournit une orientation de haut niveau de la solution envisagée afin d'atteindre les objectifs de l'engagement d'architecture. Contrairement aux diagrammes d'architecture plus formels et détaillés développés au cours des phases suivantes, le concept de solution représente une « esquisse au crayon » de la solution attendue au début de l'engagement.

Ce diagramme peut incarner les principaux objectifs, exigences (requirements) et contraintes de l'engagement et également mettre en évidence les domaines de travail à étudier plus en détail avec une modélisation d'architecture formelle.

Son objectif est d'intégrer et d'aligner rapidement les parties prenantes sur une initiative de changement particulière, afin que tous les participants comprennent ce que l'engagement d'architecture cherche à réaliser et comment on s'attend à ce qu'une approche de solution particulière réponde aux besoins de l'entreprise.

## Diagramme de modèle commercial

Un modèle décrivant la justification de la manière dont une entreprise crée, fournit et capte de la valeur.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Carte des capacités commerciales

Un diagramme qui montre les capacités commerciales dont une entreprise a besoin pour atteindre ses objectifs.

## Carte de la chaîne de valeur

Un diagramme représentant un ensemble de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

Phase B : Architecture d’entreprise

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase B (Architecture métier) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

Catalogue Organisation/Acteur

L'objectif du catalogue Organisation/Acteur est de capturer une liste définitive de tous les participants qui interagissent avec l'informatique, y compris les utilisateurs et les propriétaires de systèmes informatiques.

Le catalogue Organisation/Acteur peut être référencé lors de l’élaboration des exigences (requirements) afin de tester son exhaustivité.

Par exemple, l'exhaustivité des exigences (requirements) d'une application qui dessert les clients peut être testée en vérifiant exactement quels types de clients doivent être pris en charge et s'il existe des exigences (requirements) ou des restrictions particulières pour les types d'utilisateurs.

Le catalogue Organisation/Acteur contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■Acteur

■Emplacement (peut être inclus dans ce catalogue si un catalogue d'emplacement indépendant n'est pas maintenu)

Catalogue Pilote/But/Objectif

Le but du catalogue Pilotes/But/Objectifs est de fournir une référence inter-organisationnelle sur la manière dont une organisation répond à ses moteurs en termes pratiques à travers des buts, des objectifs et (éventuellement) des mesures.

La publication d'une répartition définitive des facteurs, buts et objectifs permet aux initiatives de changement au sein de l'entreprise d'identifier les synergies au sein de l'organisation (par exemple, plusieurs organisations tentant d'atteindre des objectifs similaires), ce qui permet à son tour d'identifier les parties prenantes et d'aligner ou de consolider les initiatives de changement associées.

Le catalogue Pilote/Goal/Objectif contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■ Chauffeur

■Objectif

■Objectif

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Mesure (peut éventuellement être incluse)

## Catalogue de rôles

L'objectif du catalogue de rôles est de fournir une liste de tous les niveaux ou zones d'autorisation au sein d'une entreprise. Souvent, la sécurité ou le comportement des applications est défini par rapport à des concepts d'autorisation compris localement qui créent des conséquences complexes et inattendues lorsqu'ils sont combinés sur le bureau de l'utilisateur.

Si les rôles sont définis, compris et alignés dans les organisations et les applications, cela permet une expérience utilisateur plus transparente et des applications généralement plus sécurisées, car les administrateurs n'ont pas besoin de recourir à des solutions de contournement pour permettre aux utilisateurs d'effectuer leur travail.

En plus de prendre en charge la définition de la sécurité pour l'entreprise, le catalogue de rôles constitue également un élément clé pour identifier les impacts de la gestion des changements organisationnels, définir les fonctions professionnelles et exécuter la formation des utilisateurs finaux.

Comme chaque rôle implique l'accès à un certain nombre de fonctions commerciales, si l'une de ces fonctions commerciales est affectée, une gestion du changement sera nécessaire, les responsabilités organisationnelles devront peut-être être redéfinies et un recyclage peut être nécessaire.

Le catalogue de rôles contient les entités de métamodèle (metamodel) suivantes :

■Rôle

Catalogue de services/fonctions métiers

L'objectif du catalogue de services/fonctions métier est de fournir une décomposition fonctionnelle sous une forme qui peut être filtrée, signalée et interrogée, en complément des diagrammes graphiques de décomposition fonctionnelle.

Le catalogue de services/fonctions métier peut être utilisé pour identifier les capacités d'une organisation et pour comprendre le niveau de gouvernance (governance) appliqué aux fonctions d'une organisation. Cette décomposition fonctionnelle peut être utilisée pour identifier les nouvelles capacités requises pour prendre en charge le changement métier ou peut être utilisée pour déterminer la portée des initiatives de changement, des applications ou des composants technologiques.

Le catalogue de services/fonctions métier contient les entités de métamodèle (metamodel) suivantes :

■Unité organisationnelle

■Fonction commerciale

■Services aux entreprises

■Service d'application (peut éventuellement être inclus ici)

## Catalogue d'emplacement

Le catalogue d'emplacements fournit une liste de tous les emplacements où une entreprise mène des opérations commerciales ou héberge des actifs architecturalement pertinents, tels que des centres de données ou des équipements informatiques d'utilisateur final.

Le maintien d'une liste définitive d'emplacements permet aux initiatives de changement de définir rapidement une portée d'emplacement et de tester son exhaustivité lors de l'évaluation des paysages actuels ou des solutions cibles proposées. Par exemple, un projet de mise à niveau des systèmes d'exploitation de bureau devra identifier tous les emplacements où les systèmes d'exploitation de bureau sont déployés.

De même, lorsque de nouveaux systèmes sont mis en œuvre, un diagramme des emplacements est essentiel pour

## Objets architecturaux
## Artefacts architecturaux par phase ADM

développer des stratégies de déploiement appropriées qui comprennent à la fois l'emplacement des utilisateurs et des applications et identifier les problèmes liés à l'emplacement, tels que l'internationalisation, la localisation, les impacts du fuseau horaire sur la disponibilité, les impacts de la distance sur la latence, les impacts du réseau sur la bande passante et l'accès.

Le catalogue d'emplacements contient les entités de métamodèle (metamodel) suivantes :

■Emplacement

Processus/Événement/Contrôle/Catalogue de produits

Le catalogue Processus/Événement/Contrôle/Produit fournit une hiérarchie de processus, d'événements qui déclenchent des processus, de sorties de processus et de contrôles appliqués à l'exécution de processus. Ce catalogue fournit un complément à tous les diagrammes de flux de processus créés et permet à une entreprise de filtrer, de créer des rapports et d'interroger plusieurs organisations et processus afin d'identifier la portée, les points communs ou l'impact.

## Pour
Par exemple, le catalogue Processus/Événement/Contrôle/Produit permet à une entreprise de visualiser les relations entre les processus et les sous-processus afin d'identifier la chaîne complète des impacts résultant de la modification d'un processus de haut niveau.

Le catalogue Process/Event/Control/Product contient les entités de métamodèle (metamodel) suivantes :

■Processus

■Événement

■Contrôle

■Produit

Catalogue Contrat/Mesure

Le catalogue Contrats/Mesures fournit une liste de tous les contrats de services convenus et des mesures attachées à ces contrats. Il s'agit de la liste principale des niveaux de service convenus dans l'ensemble de l'entreprise.

Le catalogue Contrat/Mesure contient les entités de métamodèle (metamodel) suivantes :

■Services aux entreprises

■Service d'application (en option)

■Contrat

■Mesurer

## Catalogue de capacités commerciales

Une liste de capacités qu'une entreprise peut posséder pour atteindre des objectifs spécifiques.

## Catalogue de flux de valeur

Une liste d'ensembles de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Catalogue des étapes de la chaîne de valeur

Une liste des collections de bout en bout des différentes étapes des activités à valeur ajoutée qui créent un résultat global pour le client, la partie prenante ou l'utilisateur final.

Le catalogue Value Stream Stages comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

## Catalogue de glossaires métier

Ce catalogue contient le nom et la description sans ambiguïté de tous les éléments contenus dans ou interagissant avec l'architecture d'entreprise.

Les informations facultatives pourraient inclure des synonymes d’entreprise d’éléments, des abréviations/acronymes et des relations avec d’autres éléments. Ce catalogue fournit la sémantique à utiliser par tous les analystes (par exemple, métier, information et système) pour leurs produits d'architecture, y compris les modèles d'information/données, et évolue tout au long de l'ADM.

## Matrice d'interaction commerciale

Le but de cette matrice est de décrire les interactions relationnelles entre les organisations et les fonctions commerciales au sein de l'entreprise.

Comprendre l'interaction commerciale d'une entreprise est important car cela permet de mettre en évidence la chaîne de valeur et les dépendances entre les organisations.

La matrice Interaction métier affiche les entités et relations de métamodèle (metamodel) suivantes :

■Organisation

■Fonction commerciale

■Services aux entreprises

■Business Service communique avec les relations de Business Service

■Business Service dépend des relations de Business Service

Matrice acteur/rôle

Le but de cette matrice est de montrer quels acteurs remplissent quels rôles, en soutenant la définition des exigences (requirements) en matière de sécurité et de compétences.

Comprendre les relations acteur-rôle est un outil clé pour la définition des besoins de formation, les paramètres de sécurité des utilisateurs et la gestion du changement organisationnel.

La matrice Acteur/Rôle affiche les entités et relations de métamodèle (metamodel) suivantes :

■Acteur

■Rôle

■L'acteur exécute les relations de rôle

## Objets architecturaux
## Artefacts architecturaux par phase ADM

Matrice de chaîne de valeur/capacité

Le but de cette matrice est de montrer les capacités requises pour prendre en charge chaque étape d'une chaîne de valeur.

Matrice de stratégie/capacité

Le but de cette matrice est de montrer les capacités requises pour soutenir des déclarations de stratégie spécifiques.

Matrice de capacité/organisation

Le but de cette matrice est de montrer les éléments d'organisation qui mettent en œuvre chaque capacité. La matrice Capacité/Organisation comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

■Unité organisationnelle

## Diagramme de l'empreinte commerciale

Un diagramme d'empreinte commerciale décrit les liens entre les objectifs commerciaux, les unités organisationnelles, les fonctions commerciales et les services, et mappe ces fonctions aux composants techniques fournissant la capacité requise.

Un diagramme Business Footprint fournit une traçabilité claire entre un composant technique et l'objectif commercial qu'il satisfait, tout en démontrant également l'appropriation des services identifiés.

Un diagramme d'empreinte commerciale démontre uniquement les faits clés liant les fonctions de l'unité organisationnelle à la fourniture de services et est utilisé comme plate-forme de communication pour les parties prenantes de niveau supérieur (CxO).

Diagramme de services/informations aux entreprises

Le diagramme Service métier/Informations montre les informations nécessaires pour prendre en charge un ou plusieurs services métier. Le diagramme Service métier/Informations montre quelles données sont consommées ou produites par un service métier et peut également montrer la source des informations.

Le diagramme Service Métier/Information montre une première représentation des informations présentes dans l'architecture et constitue donc une base d'élaboration et d'affinement au sein de la Phase C (Architecture des Données).

## Diagramme de décomposition fonctionnelle

Le but du diagramme de décomposition fonctionnelle est de montrer sur une seule page les capacités d'une organisation qui sont pertinentes pour la prise en compte d'une architecture. En examinant les capacités d’une organisation d’un point de vue fonctionnel, il est possible de développer rapidement des modèles de ce que fait l’organisation sans se laisser entraîner dans un long débat sur la manière dont l’organisation le fait.

Une fois qu'un diagramme de décomposition fonctionnelle de base a été développé, il devient possible de superposer des cartes thermiques sur ce diagramme pour montrer la portée et les décisions. Par exemple, les capacités à mettre en œuvre dans les différentes phases d'un programme de changement.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Diagramme du cycle de vie du produit

Ce diagramme montre les transitions d'état possibles d'un produit commercial, depuis sa création ou sa réception jusqu'à sa vente, son élimination ou sa destruction.

Le produit peut être un produit de toute nature (physique, logiciel ou service).

Diagramme de but/objectif/service métier

Le but d’un diagramme But/Objectif/Service métier est de définir les manières dont un service métier contribue à la réalisation d’une vision ou d’une stratégie commerciale.

Les services métiers sont associés aux moteurs, buts, objectifs et mesures qu'ils prennent en charge, permettant à l'entreprise de comprendre quels services métiers contribuent à des aspects similaires de la performance commerciale. Le diagramme But/Objectif/Service métier fournit également des informations qualitatives sur ce qui constitue des performances élevées pour un service métier particulier.

## Diagramme de cas d'utilisation métier

Un diagramme de cas d'utilisation métier affiche les relations entre les consommateurs et les fournisseurs de services métier. Les services métiers sont consommés par des acteurs ou d'autres services métiers et le diagramme de cas d'utilisation métier apporte une richesse supplémentaire dans la description des capacités métiers en illustrant comment et quand ces capacités sont utilisées.

L'objectif du diagramme de cas d'utilisation métier est d'aider à décrire et à valider l'interaction entre les acteurs et leurs rôles dans les processus et les fonctions. Au fur et à mesure que l'architecture progresse, le cas d'utilisation peut évoluer du niveau métier pour inclure les détails des données, des applications et de la technologie. Les cas d'utilisation d'architecture commerciale peuvent également être réutilisés dans les travaux de conception de systèmes.

## Diagramme de décomposition de l'organisation

Un diagramme de décomposition organisationnelle décrit les liens entre l'acteur, les rôles et l'emplacement au sein d'un arbre organisationnel.

Une carte organisationnelle doit fournir une chaîne de commandement des propriétaires et des décideurs de l'organisation. Bien que le diagramme de décomposition de l'organisation n'ait pas pour but de lier l'objectif à l'organisation, il devrait être possible de relier intuitivement les objectifs aux parties prenantes à partir du diagramme de décomposition de l'organisation.

## Diagramme de flux de processus

L'objectif du diagramme de flux de processus est de décrire tous les modèles et mappages liés à l'entité du métamodèle (metamodel) de processus.

Les diagrammes de flux de processus montrent un flux séquentiel de contrôle entre les activités et peuvent utiliser des techniques de couloir pour représenter la propriété et la réalisation des étapes du processus. Par exemple, l'application qui prend en charge une étape de processus peut être affichée sous forme de couloir.

En plus d'afficher une séquence d'activités, les flux de processus peuvent également être utilisés pour détailler les contrôles qui s'appliquent à un processus, les événements qui déclenchent ou résultent de l'achèvement d'un processus, ainsi que les produits générés par l'exécution du processus.

Les diagrammes de flux de processus sont utiles pour élaborer l'architecture avec des spécialistes du sujet, car ils permettent au spécialiste de décrire « comment le travail est effectué » pour une fonction particulière. Grâce à ce processus, chaque étape du processus peut devenir une fonction plus fine et peut ensuite être élaborée à son tour comme un processus.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Diagramme d'événement commercial

L'objectif du diagramme d'événements métier est de décrire la relation entre les événements et le processus.

Certains événements - tels que l'arrivée de certaines informations (par exemple, le client soumet une commande client) ou un certain moment (par exemple, la fin du trimestre fiscal) - nécessitent que des travaux et certaines actions soient entrepris au sein de l'entreprise. Ceux-ci sont souvent appelés « événements commerciaux » ou simplement « événements » et sont considérés comme des déclencheurs d’un processus. Il est important de noter que l’événement doit déclencher un processus et générer une réponse ou un résultat commercial.

## Carte des capacités commerciales

Un diagramme qui montre les capacités commerciales dont une entreprise a besoin pour atteindre ses objectifs.

Les capacités métier peuvent être décomposées en sous-capacités.

## Carte de la chaîne de valeur

Un diagramme représentant un ensemble de bout en bout d'activités à valeur ajoutée qui créent un résultat global pour un client, une partie prenante ou un utilisateur final.

La cartographie de la chaîne de valeur comprend les entités de métamodèle (metamodel) suivantes :

■Capacité commerciale

■flux de valeur (value streams)

## Carte de l'organisation

Un diagramme montrant les relations entre les principales entités qui composent l'entreprise, ses partenaires et ses parties prenantes.

## Carte d'informations

Ensemble de concepts d’information et de leurs relations les uns avec les autres. Les concepts d’information reflètent en effet le vocabulaire des affaires ; par exemple, client, compte ou produit. La cartographie des informations dans l'architecture métier commence par la liste des éléments les plus importants pour l'entreprise ainsi que la manière dont ils sont décrits en termes commerciaux.

Phase C : Architecture des données

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase C (architecture de données) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

Catalogue d'entités de données/composants de données

Ce catalogue identifie et maintient une liste des données utilisées dans l'entreprise, reliant les entités de données aux composants de données montrant comment les entités de données sont structurées.

Son objectif est de :

■Identifier toutes les données utilisées dans l'entreprise

■Encourager une utilisation efficace des données

Le catalogue Entité de données/Composant de données contient les entités de métamodèle (metamodel) suivantes :

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Entité de données

■Composant de données logiques

■Composant de données physiques

Matrice des entités de données/fonctions commerciales

L’objectif de la matrice Entité de données/Fonction commerciale est de décrire la relation entre les entités de données et les fonctions commerciales au sein de l’entreprise. Les fonctions métier sont prises en charge par des services métier avec des limites explicitement définies et seront prises en charge et réalisées par des processus métier. Le mappage de la relation Entité de Données-Fonction Métier permet d'effectuer les opérations suivantes :

■Attribuer la propriété des entités de données aux organisations

■ Comprendre les exigences (requirements) d'échange de données et d'informations des services métiers

■ Soutenir l'analyse des écarts et déterminer si des entités de données sont manquantes et doivent être créées

■ Définir l'application d'origine, l'application d'enregistrement et l'application de référence pour les entités de données

■Permettre le développement de programmes de gouvernance (governance) des données dans toute l'entreprise (établir un gestionnaire de données, développer des normes de données pertinentes pour la fonction commerciale, etc.)

La matrice Entité de données/Fonction métier affiche les entités et relations suivantes :

■Entité de données

■Fonction commerciale

■Relation de l'entité de données avec l'unité organisationnelle propriétaire

Application/Matrice de données

Le but de la matrice Application/Données est de décrire la relation entre les applications (c'est-à-dire les composants d'application) et les entités de données auxquelles elles accèdent et sont mises à jour.

Les applications créeront, liront, mettront à jour et supprimeront des entités de données spécifiques qui leur sont associées. Par exemple, une application de gestion de la relation client (CRM) créera, lira, mettra à jour et supprimera les informations sur l'entité client.

Les entités de données dans un environnement de package/services packagés peuvent être classées en données de base, données de référence, données transactionnelles, données de contenu et données historiques. Les applications qui fonctionnent sur les entités de données comprennent les applications transactionnelles, les applications de gestion de l'information et les applications d'entrepôt métier.

Le mappage de la relation Composant d'Application-Entité de Données est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'accès aux données à des applications spécifiques de l'organisation

■ Comprendre le degré de duplication des données au sein de différentes applications et l'ampleur du cycle de vie des données

■ Comprendre où les mêmes données sont mises à jour par différentes applications

## Objets architecturaux
## Artefacts architecturaux par phase ADM

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

La matrice Application/Données est un tableau bidimensionnel avec un composant d’application logique sur un axe et une entité de données sur l’autre axe.

## Diagramme de données conceptuelles

L'objectif principal du diagramme de données conceptuelles est de décrire les relations entre les entités de données critiques au sein de l'entreprise. Ce diagramme est développé pour répondre aux préoccupations des parties prenantes de l'entreprise.

Les techniques utilisées comprennent :

■Modèles de relations d'entité

■Diagrammes de classes UML simplifiés

## Diagramme de données logiques

L'objectif principal du diagramme de données logiques est de montrer des vues logiques des relations entre les entités de données critiques au sein de l'entreprise. Ce diagramme est développé pour répondre aux préoccupations de :

■Développeurs d'applications

■Concepteurs de bases de données

## Diagramme de diffusion des données

L'objectif du diagramme de diffusion des données est de montrer la relation entre l'entité de données, le service métier et les composants d'application. Le diagramme montre comment les entités logiques doivent être physiquement réalisées par les composants d'application. Cela permet de réaliser un dimensionnement efficace et d’affiner l’empreinte informatique. De plus, en attribuant une valeur commerciale aux données, il est possible d’obtenir une indication de la criticité commerciale des composants applicatifs.

De plus, le diagramme peut montrer la réplication des données et la propriété de l'application de la référence principale pour les données. Dans ce cas, il peut afficher deux copies et la relation maître-copie entre elles. Ce diagramme peut inclure des services ; c'est-à-dire que les services encapsulent les données et résident dans une application, ou les services qui résident sur une application et accèdent aux données encapsulées dans l'application.

## Diagramme de sécurité des données

Ce diagramme montre quelles données sont accessibles par quels rôles, unités d'organisation et applications. Il peut être représenté sous forme de diagramme ou présenté sous forme de matrice.

Son objectif est de :

■ Démontrer la conformité aux lois et réglementations sur la confidentialité des données

■Afficher les menaces de sécurité résultant de l'accès aux données

■Afficher quelles parties extérieures à l'organisation ont accès aux données

■Afficher les mesures de sécurité appliquées à l'accès aux données

## Artefacts architecturaux par phase ADM
## Objets architecturaux

## Diagramme de migration de données

Ce diagramme montre comment les données sont extraites de la ligne de base ou des emplacements sources et chargées dans les emplacements cibles. Il peut montrer où les données sont transformées et/ou nettoyées en cours de route. Dans la phase C de l’ADM, le diagramme sera probablement présenté à un niveau général. Plus tard, il peut être élaboré pour montrer quels éléments de données sources correspondent à quels éléments de données cibles.

## Diagramme du cycle de vie des données

Le diagramme du cycle de vie des données est un élément essentiel de la gestion des données métier tout au long de leur cycle de vie, depuis la conception jusqu'à leur élimination dans les contraintes du processus métier.

Les données sont considérées comme une entité à part entière, découplée des processus et activités métiers. Chaque changement d'état est représenté sur le diagramme qui peut inclure l'événement ou les règles qui déclenchent ce changement d'état.

La séparation des données du processus permet d'identifier les exigences (requirements) communes en matière de données, ce qui permet de réaliser plus efficacement le partage des ressources.

Phase C : Architecture des applications

Ce qui suit décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase C (architecture d'application) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue du portefeuille d'applications

Le but de ce catalogue est d'identifier et de maintenir une liste de toutes les applications de l'entreprise. Cette liste aide à définir la portée horizontale des initiatives de changement qui peuvent avoir un impact sur des types particuliers d'applications. Un portefeuille d'applications convenu permet de définir et de régir un ensemble standard d'applications.

Le catalogue Application Por tfolio fournit une base sur laquelle baser les matrices et diagrammes restants. C'est généralement le point de départ de la phase d'architecture d'application.

Le catalogue du portefeuille d'applications contient les entités de métamodèle (metamodel) suivantes :

■Service d'applications

■Composant d'application logique

■Composant d'application physique

## Catalogue d'interfaces

L'objectif du catalogue d'interfaces est de définir et de documenter les interfaces entre les applications afin de permettre de définir le plus tôt possible les dépendances globales entre les applications.

Les applications créeront, liront, mettront à jour et supprimeront des données dans d'autres applications ; ceci sera réalisé par une sorte d'interface, que ce soit via un fichier batch chargé périodiquement, une connexion directe à la base de données d'une autre application, ou via une forme d'API ou de service Web.

Le mappage de la relation entité Composant d'Application-Composant d'Application est une étape importante car il permet d'effectuer les opérations suivantes :

## Objets architecturaux
## Artefacts architecturaux par phase ADM

■Comprendre le degré d'interaction entre les applications, en identifiant celles qui sont centrales en termes de dépendances avec d'autres applications

■Comprendre le nombre et les types d'interfaces entre les applications

■Comprendre le degré de duplication des interfaces entre applications

■Identifier le potentiel de simplification des interfaces lors de la prise en compte de l'application cible
## Portefeuille

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

Le catalogue d'interface contient les entités de métamodèle (metamodel) suivantes :

■Composant d'application logique

■Composant d'application physique

■L'application communique avec la relation d'application

Matrice application/organisation

Le but de cette matrice est de décrire la relation entre les applications et les unités organisationnelles au sein de l'entreprise.

Les opérations commerciales sont exécutées par des unités organisationnelles. Certaines des opérations et services exécutés par ces unités organisationnelles seront pris en charge par des applications. Le mappage de la relation Composant Applicatif-Unité Organisationnelle est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux unités d'organisation qui effectuent des opérations commerciales.

■ Comprendre les exigences (requirements) de support applicatif des services et processus métier exécutés par une unité organisationnelle

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par une unité d'organisation particulière

La matrice Application/Organisation est un tableau bidimensionnel avec le composant d’application logique/physique sur un axe et l’unité d’organisation sur l’autre axe.

La relation entre ces deux entités est un composite d'un certain nombre de relations de métamodèle (metamodel) qui doivent être validées :

■Services propres aux unités organisationnelles

■Les acteurs appartenant aux unités organisationnelles utilisent les services

■Les services sont réalisés par des composants d'application logiques/physiques

## Artefacts architecturaux par phase ADM
## Objets architecturaux

Matrice rôle/application

L'objectif de la matrice Rôle/Application est de décrire la relation entre les applications et les rôles métier qui les utilisent au sein de l'entreprise.

Les personnes dans une organisation interagissent avec les applications. Au cours de cette interaction, ces personnes assument un rôle spécifique pour accomplir une tâche ; par exemple, acheteur de produits.

Le mappage de la relation Composant d'Application-Rôle est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux rôles spécifiques de l'organisation

■ Comprendre les exigences (requirements) de sécurité des applications des services et processus métier prenant en charge la fonction, et vérifier qu'elles sont conformes à la politique actuelle.

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par un rôle métier particulier ; essentiel dans toute évolution vers l’informatique basée sur les rôles

La matrice Rôle/Application est un tableau bidimensionnel avec le composant d'application logique sur un axe et le rôle sur l'autre axe.

Matrice application/fonction

L'objectif de la matrice Application/Fonction est de décrire la relation entre les applications et les fonctions métier au sein de l'entreprise.

Les fonctions commerciales sont exécutées par des unités organisationnelles. Certaines fonctions et services commerciaux seront pris en charge par des applications. Le mappage de la relation Composant Applicatif-Fonction est une étape importante car il permet d'effectuer les opérations suivantes :

■ Attribuer l'utilisation des applications aux fonctions métier qu'elles prennent en charge

■Comprendre les exigences (requirements) de support applicatif des services et processus métier exécutés

■ Soutenez l'analyse des écarts et déterminez si l'une des applications manque et doit par conséquent être créée.

■Définir l'ensemble d'applications utilisé par une fonction métier particulière

La matrice Application/Fonction est un tableau bidimensionnel avec le composant d’application logique sur un axe et la fonction sur l’autre axe.

La relation entre ces deux entités est un composite d'un certain nombre de relations de métamodèle (metamodel) qui doivent être validées :

■La fonction est délimitée par Service

■Les services sont réalisés par des composants d'application logiques/physiques

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Matrice d'interaction avec les applications

L'objectif de la matrice d'interaction avec les applications est de décrire les relations de communication entre les applications.

La cartographie des interactions applicatives montre sous forme matricielle l'équivalent du Catalogue d'Interfaces ou d'un diagramme de Communication d'Application.

La matrice d'interaction avec l'application est un tableau bidimensionnel avec le service d'application, le composant d'application logique et le composant d'application physique sur les lignes et les colonnes du tableau.

Les relations décrites par cette matrice comprennent :

■Application Service consomme Application Service

■Le composant d'application logique communique avec le composant d'application logique

■Le composant d'application physique communique avec le composant d'application physique

## Schéma de communication des applications

L’objectif du diagramme de communication d’application est de décrire tous les modèles et mappages liés à la communication entre les applications dans l’entité métamodèle (metamodel).

Il montre les composants de l'application et les interfaces entre les composants.
## Les interfaces peuvent être
associés aux entités de données, le cas échéant. Les applications peuvent être associées à des services commerciaux, le cas échéant.
## La communication doit être logique et ne doit montrer que
technologie intermédiaire lorsqu’elle est pertinente sur le plan architectural.

## Diagramme d'emplacement de l'application et de l'utilisateur

Le diagramme Application et emplacement de l’utilisateur montre la répartition géographique des applications. Il peut être utilisé pour montrer où les applications sont utilisées par l'utilisateur final ; la distribution de l'endroit où l'application hôte est exécutée et/ou livrée dans des scénarios de client léger ; la répartition des endroits où les applications sont développées, testées et publiées ; etc

L’analyse peut révéler des opportunités de rationalisation, ainsi que des duplications et/ou des lacunes.

L'objectif de ce diagramme est de décrire clairement les emplacements commerciaux à partir desquels les utilisateurs professionnels interagissent généralement avec les applications, mais également l'emplacement d'hébergement de l'infrastructure applicative.

Le schéma permet :

■Identification du nombre d'instances de package nécessaires pour prendre en charge suffisamment la population d'utilisateurs qui peut être répartie géographiquement

■Estimation du nombre et du type de licences utilisateurs du package ou autre logiciel

■Estimation du niveau de support nécessaire aux utilisateurs et de la localisation du centre de support

■Sélection des outils de gestion du système, de la structure et du système de gestion requis pour prendre en charge les utilisateurs/clients/partenaires de l'entreprise à la fois localement et à distance.

■Une planification appropriée des composantes technologiques de l'entreprise, à savoir le dimensionnement des serveurs et la bande passante du réseau, etc.

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■ Considérations relatives aux performances lors de la mise en œuvre de solutions d'architecture d'application et technologique

Les utilisateurs interagissent généralement avec les applications de diverses manières ; par exemple :

■Pour soutenir les opérations de l'entreprise au quotidien

■Participer à l'exécution d'un processus métier

■Pour accéder à l'information (recherche, lecture)

■Pour développer l'application

■Pour administrer et maintenir l'application

## Diagramme de cas d'utilisation de l'application

Un diagramme de cas d'utilisation d'application affiche les relations entre les consommateurs et les fournisseurs de services d'application. Les services d'application sont consommés par des acteurs ou d'autres services d'application et le diagramme de cas d'utilisation de l'application fournit une richesse supplémentaire dans la description des fonctionnalités de l'application en illustrant comment et quand cette fonctionnalité est utilisée.

L'objectif du diagramme de cas d'utilisation d'application est d'aider à décrire et à valider l'interaction entre les acteurs et leurs rôles avec les applications. Au fur et à mesure que l’architecture progresse, le cas d’utilisation peut évoluer des informations fonctionnelles pour inclure des détails de réalisation technique.

Les cas d'utilisation d'applications peuvent également être réutilisés dans des travaux de conception de systèmes plus détaillés.

## Diagramme de gérabilité d'entreprise

Le diagramme Enterprise Manageability montre comment une ou plusieurs applications interagissent avec les composants applicatifs et technologiques qui prennent en charge la gestion opérationnelle d'une solution.

Ce diagramme est en réalité un filtre sur le diagramme de communication d'application, spécifiquement pour les logiciels de gestion d'entreprise.

L'analyse peut révéler des doublons, des lacunes et des opportunités dans le fonctionnement de la gestion des services informatiques d'une organisation.

Diagramme de réalisation de processus/application

L'objectif du diagramme Processus/Réalisation d'application est de décrire clairement la séquence d'événements lorsque plusieurs applications sont impliquées dans l'exécution d'un processus métier.

Il améliore le diagramme de communication d'application en l'augmentant avec toutes les contraintes de séquençage et les points de transfert entre le traitement par lots et en temps réel.

Il permettrait d'identifier les séquences complexes qui pourraient être simplifiées et d'identifier les points de rationalisation possibles dans l'architecture afin de fournir des informations plus opportunes aux utilisateurs professionnels. Il peut également identifier des améliorations de l'efficacité des processus susceptibles de réduire le trafic d'interaction entre les applications.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Schéma de génie logiciel

Le diagramme de génie logiciel divise les applications en packages, modules, services et opérations du point de vue du développement.

Il permet une analyse d’impact plus détaillée lors de la planification des étapes de migration et de l’analyse des opportunités et des solutions.

Il est idéal pour les équipes de développement d'applications et les équipes de gestion d'applications lorsqu'elles gèrent des environnements de développement complexes.

## Diagramme de migration d'applications

Le diagramme de migration d'application identifie la migration d'application de la ligne de base vers les composants d'application cible. Il permet une estimation plus précise des coûts de migration en montrant précisément quelles applications et interfaces doivent être cartographiées entre les étapes de migration.

Il identifierait les applications temporaires, les zones de préparation et l'infrastructure requise pour prendre en charge les migrations (par exemple, environnements d'exécution parallèle, etc.).

## Diagramme de distribution de logiciels

Le diagramme de distribution de logiciels montre comment les logiciels d'application sont structurés et distribués dans l'ensemble du parc. Il est utile dans les projets de mise à niveau de systèmes ou de consolidation d’applications.

Ce diagramme montre comment les applications physiques sont réparties sur la technologie physique et l'emplacement de cette technologie.

Cela permet d'avoir une vision claire de la façon dont le logiciel est hébergé, mais permet également au personnel des opérations gérées de comprendre comment ce logiciel d'application est maintenu une fois installé.

Phase D : Architecture technologique

La section suivante décrit les catalogues, les matrices et les diagrammes qui peuvent être créés dans le cadre de la phase D (Architecture technologique) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue des normes technologiques

Le catalogue des normes technologiques documente les normes convenues pour la technologie dans l'ensemble de l'entreprise, couvrant les technologies et les versions, les cycles de vie technologiques et les cycles d'actualisation de la technologie.

Selon l'organisation, cela peut également inclure des informations sur les normes spécifiques à l'emplacement ou au domaine d'activité.

Ce catalogue fournit un aperçu des technologies standard d'entreprise qui sont ou peuvent être déployées et permet également d'identifier les écarts au sein de l'entreprise.

Le catalogue Technology Standards contient les entités de métamodèle (metamodel) suivantes :

■Service technologique

■ Composant technologique logique

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Composante de technologie physique

Si des normes technologiques sont actuellement en place, appliquez-les au catalogue du portefeuille technologique pour obtenir une vue de base de la conformité aux normes technologiques.

## Catalogue du portefeuille technologique

L'objectif de ce catalogue est d'identifier et de maintenir une liste de toutes les technologies utilisées dans l'entreprise, y compris le matériel, les logiciels d'infrastructure et les logiciels d'application. Un portefeuille technologique convenu prend en charge la gestion du cycle de vie des produits et versions technologiques et constitue également la base de la définition des normes technologiques.

Le catalogue du portefeuille technologique fournit une base sur laquelle baser les matrices et diagrammes restants. C'est généralement le point de départ de la phase d'architecture technologique.

Les registres et référentiels technologiques contribuent également à ce catalogue du point de vue de la référence et de la cible.

Les technologies du catalogue doivent être classées par rapport à la taxonomie définie utilisée dans l'entreprise, telle que le TOGAF TRM - voir le Guide de la série TOGAF® : Le modèle de référence technique (TRM) TOGAF® - adapté si nécessaire pour s'adapter à la classification des produits technologiques utilisés.

Le catalogue du portefeuille technologique contient les entités de métamodèle (metamodel) suivantes :

■Service technologique

■ Composant technologique logique

■Composante de technologie physique

Matrice des applications/technologies

La matrice Application/Technologie documente la cartographie des applications par rapport à la plate-forme technologique.

Cette matrice doit être alignée et compléter un ou plusieurs diagrammes de décomposition de plate-forme.

La matrice Application/Technologie montre :

■Composants d'application logiques/physiques

■Services, composants technologiques logiques et composants technologiques physiques

■Le composant technologique physique réalise les relations entre les composants d'application physique

## Diagramme des environnements et des emplacements

Le diagramme Environnements et emplacements décrit quels emplacements hébergent quelles applications, identifie quelles technologies et/ou applications sont utilisées à quels emplacements, et enfin identifie les emplacements à partir desquels les utilisateurs professionnels interagissent généralement avec les applications.

Ce diagramme doit également montrer l'existence et l'emplacement des différents environnements de déploiement, y compris les environnements de non-production, tels que le développement et la pré-production.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Diagramme de décomposition de la plate-forme

Le diagramme de décomposition de la plate-forme décrit la plate-forme technologique qui prend en charge les opérations de l'architecture des systèmes d'information. Le diagramme couvre tous les aspects de la plate-forme d'infrastructure et donne un aperçu de la plate-forme technologique de l'entreprise. Le diagramme peut être étendu pour mapper la plate-forme technologique aux composants d'application appropriés dans un domaine fonctionnel ou de processus spécifique. Ce diagramme peut montrer des détails de spécifications, tels que les versions du produit, le nombre de processeurs, etc. ou peut simplement être un « graphique visuel » informel fournissant un aperçu de l'environnement technique.

Le diagramme doit montrer clairement les applications d'entreprise. La plate-forme technologique pour chaque domaine d'application peut en outre être décomposée comme suit :

■Matériel :

- Composants technologiques logiques (avec attributs)

- Composants technologiques physiques (avec attributs)

■Logiciel :

- Composants technologiques logiques (avec attributs)

- Composants technologiques physiques (avec attributs)

En fonction de la portée du travail sur l'architecture d'entreprise, des informations technologiques multiplateformes supplémentaires (par exemple, les communications, les télécommunications et les informations vidéo) peuvent être traitées.

## Diagramme de traitement

Le diagramme de traitement se concentre sur les unités de code/configuration déployables et sur la manière dont celles-ci sont déployées sur la plate-forme technologique. Une unité de déploiement représente le regroupement de fonctionnalités métier, de services ou de composants d'application. Le diagramme de traitement aborde les éléments suivants :

■Quel ensemble de composants d'application doit être regroupé pour former une unité de déploiement

■Comment une unité de déploiement se connecte/interagit avec une autre (LAN, WAN et protocoles applicables)

■Comment la configuration des applications et les modèles d'utilisation génèrent des exigences (requirements) de charge ou de capacité pour différents composants technologiques

L'organisation et le regroupement des unités de déploiement dépendent des problèmes de séparation des couches de présentation, de logique métier et de stockage de données, ainsi que des exigences (requirements) de niveau de service des composants. Par exemple, l'unité de déploiement de la couche de présentation est regroupée selon les éléments suivants :

■ Composants d'application qui fournissent une interface utilisateur ou des fonctions d'accès utilisateur

■Composants d'application différenciés par emplacement et rôles d'utilisateur

Il existe plusieurs considérations pour déterminer la manière dont les composants d’application sont regroupés. Chaque unité de déploiement est composée de sous-unités, telles que :

■Installation : partie qui contient le code exécutable ou la configuration du package (dans le cas des packages)

■Exécution : composant d'application avec son état associé au moment de l'exécution

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■Persistance : données qui représentent l'état persistant du composant d'application

Enfin, ces unités de déploiement sont déployées sur des composants technologiques dédiés ou partagés (poste de travail, serveur web, serveur d'applications ou serveur de base de données, etc.). Il est important de noter que le traitement technologique peut influencer et avoir des implications sur la définition et la granularité des services.

Schéma informatique/matériel en réseau

En commençant par la transformation des mainframes en systèmes client-serveur et plus tard avec l’avènement du commerce électronique et du J2EE, les grandes entreprises se sont principalement tournées vers un environnement informatique distribué fortement basé sur le réseau, avec des pare-feux et des zones démilitarisées. Actuellement, la plupart des applications disposent d'une interface Web et, en examinant l'architecture de déploiement de ces applications, il est très courant de trouver trois couches distinctes dans le paysage réseau : à savoir une couche de présentation Web, une couche de logique métier ou d'application et une couche de stockage de données back-end. Il est courant que les applications soient déployées et hébergées dans un environnement d'infrastructure partagé et commun.

Il devient donc extrêmement critique de documenter le mappage entre les applications logiques et les composants technologiques (par exemple, le serveur) qui prennent en charge l'application à la fois dans les environnements de développement et de production. L'objectif de ce diagramme est de montrer la vue logique « tel que déployé » des composants d'application logiques dans un environnement informatique de réseau distribué. Le diagramme est utile pour les raisons suivantes :

■Permettre de comprendre quelle application est déployée à quel endroit dans l'environnement informatique en réseau distribué

■Établir l'autorisation, la sécurité et l'accès à ces composants technologiques

■ Comprendre l'architecture technologique qui prend en charge les applications lors de la résolution des problèmes et du dépannage.

■ Isoler les problèmes de performances rencontrés par les applications, déterminer s'ils sont liés au code de l'application ou à la plate-forme technologique, et effectuer la mise à niveau nécessaire vers des composants technologiques physiques spécifiques

■Identifier les domaines d'optimisation au fur et à mesure que de nouvelles technologies sont disponibles, ce qui permettra à terme de réduire les coûts.

■Permettre l'audit des applications/technologies et prouver la conformité aux normes technologiques de l'entreprise

■ Servir d'outil important pour introduire des changements dans l'architecture technologique, soutenant ainsi une gestion efficace du changement.

■Établir la traçabilité et modifier l'adresse du point final de l'application tout en déplaçant l'application d'un environnement partagé vers un environnement dédié ou vice versa

La portée du diagramme peut être définie de manière appropriée pour couvrir une application spécifique, une fonction métier ou l'ensemble de l'entreprise. S’il est choisi pour être développé au niveau de l’entreprise, le paysage informatique en réseau peut également être décrit d’une manière indépendante des applications.

## Objets architecturaux
## Artefacts architecturaux par phase ADM

## Schéma de réseau et de communication

Le diagramme Réseau et communications décrit les moyens de communication - la méthode d'envoi et de réception d'informations - entre ces actifs dans l'architecture technologique ; dans la mesure où le choix des solutions packagées dans les architectures précédentes impose des exigences (requirements) spécifiques sur les communications entre les applications.

Le diagramme Réseau et communications prendra en compte les connexions logiques entre les composants client et serveur et identifiera les limites du réseau et l'infrastructure réseau requise pour mettre en œuvre physiquement ces connexions. Il ne décrit pas le format ni le contenu des informations, mais abordera les questions de protocole et de capacité.

Phase E : opportunités et solutions

La section suivante décrit les catalogues, matrices et diagrammes qui peuvent être créés dans le cadre de la phase E (opportunités et solutions) comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Diagramme de contexte du projet

Un diagramme de contexte de projet montre la portée d’un lot de travaux à mettre en œuvre dans le cadre d’une feuille de route de transformation plus large. Le diagramme de contexte du projet relie un lot de travaux aux organisations, fonctions, services, processus, applications, données et technologies qui seront ajoutés, supprimés ou impactés par le projet.

Le diagramme de contexte de projet est également un outil précieux pour la gestion de portefeuille de projets et la mobilisation de projets.

## Diagramme des avantages

Le diagramme des avantages montre les opportunités identifiées dans une définition d'architecture, classées en fonction de leur taille relative, de leurs avantages et de leur complexité. Ce diagramme peut être utilisé par les parties prenantes pour effectuer une sélection, une priorisation et un séquencement des décisions sur les opportunités identifiées.

## Gestion des exigences

La section suivante décrit les catalogues, les matrices et les diagrammes qui peuvent être créés au cours de la phase de gestion des exigences (requirements), comme décrit dans la norme TOGAF - Méthode de développement d'architecture.

## Catalogue des exigences

Le catalogue des exigences (requirements) capture les choses que l'entreprise doit faire pour atteindre ses objectifs. Les exigences (requirements) générées par les missions d'architecture sont généralement mises en œuvre par le biais d'initiatives de changement identifiées et définies au cours de la phase E (opportunités et solutions). Les exigences (requirements) peuvent également être utilisées comme outil d’assurance qualité pour garantir qu’une architecture particulière est adaptée à son objectif (c’est-à-dire que l’architecture peut répondre à toutes les exigences (requirements) identifiées).

Le catalogue exigences (requirements) contient les entités de métamodèle (metamodel) suivantes :

## Artefacts architecturaux par phase ADM
## Objets architecturaux

■exigence (requirement)

■ Hypothèse

■Contrainte

■Écart

Ce chapitre fournit des descriptions des livrables (deliverables) référencés dans l'ADM.

## Introduction

Ce chapitre définit les livrables (deliverables) qui seront généralement consommés et produits tout au long du cycle TOGAF ADM. Étant donné que les livrables (deliverables) sont généralement les produits de travail contractuels ou formels d'un projet d'architecture, il est probable que ces livrables (deliverables) seront limités ou modifiés par tout projet global ou gestion de processus pour l'entreprise (tel que CMMI®, PRINCE2®, PMBOK® ou MSP®).

Ce chapitre vise donc à fournir une base typique de livrables (deliverables) d'architecture afin de mieux définir les activités requises dans l'ADM et de servir de point de départ pour l'adaptation au sein d'une organisation spécifique.

Le cadre de contenu TOGAF (voir chapitre 1) identifie les livrables (deliverables) qui sont produits comme résultats de l'exécution du cycle ADM et potentiellement consommés comme intrants à d'autres points de l'ADM. D'autres livrables (deliverables) peuvent être produits ailleurs et consommés par le SMA.

Les livrables (deliverables) produits par l’exécution de l’ADM sont présentés dans le tableau ci-dessous.

## Livrable
Sortie de... Entrée vers...
## Blocs de construction d'architecture
F, H A, B, C, D, E (voir section 4.2.1)
## Contrat d'Architecture
##G
G, H (voir section 4.2.2)
## Document de définition de l'architecture
A, B, C, D, E, F B, C, D, E, F, G, H (voir section 4.2.3)
## Principes d'architecture
Préliminaire, Préliminaire, A, B, C, D A, B, C, D, E, F, G, H (voir la section 4.2.4)
## Dépôt d'architecture
## Préliminaire
Préliminaire, A, B, C, D, E, F, G, H (voir section 4.2.5)
## Gestion des exigences
## Exigences architecturales
B, C, D, E, F, C, D,
## Gestion des exigences Gestion des exigences
Spécification (voir section 4.2.6)
## Feuille de route architecturale
B, C, D, E, F B, C, D, E, F (voir section 4.2.7)
## Vision architecturale
A, E B, C, D, E, F, G, H,
## Gestion des exigences
(voir section 4.2.8)

Principes commerciaux préliminaires, A, B A, B, objectifs commerciaux et moteurs commerciaux

### Tableau 1 (page 73)

| livrable (deliverable) | Sortie de... | Entrée dans... |
| --- | --- | --- |
| Éléments de base de l'architecture (voir section 4.2.1) | F, H | A, B, C, D, E |
| Contrat d'architecture (voir section 4.2.2) | G | G, H |
| Document de définition de l'architecture (voir section 4.2.3) | A, B, C, D, E, F | B, C, D, E, F, G, H |
| Principes d'architecture (voir section 4.2.4) | Préliminaire, A, B, C, D | Préliminaires, A, B, C, D, E, F, G, H |
| Référentiel d'architecture (voir section 4.2.5) | Préliminaire | Préliminaires, A, B, C, D, E, F, G, H, Gestion des exigences (requirements) |
| Spécification des exigences (requirements) d'architecture (voir la section 4.2.6) | B, C, D, E, F, Gestion des exigences (requirements) | C, D, Gestion des exigences (requirements) |
| Feuille de route de l'architecture (voir section 4.2.7) | B, C, D, E, F | B, C, D, E, F |
| Vision de l'architecture (voir section 4.2.8) | A, E | B, C, D, E, F, G, H, Gestion des exigences (requirements) |
| Principes commerciaux, objectifs commerciaux et moteurs commerciaux | Préliminaires, A, B | UNE, B |

##Présentation
## Livrables d'architecture

## Livrable
Sortie de... Entrée vers... (voir Section 4.2.9)
## Évaluation des capacités
A, E B, C, D, E, F (voir section 4.2.10)
## Demande de modification
F, G, H - (voir section 4.2.11)
## Plan de communication
##A
B, C, D, E, F (voir section 4.2.12)
## Évaluation de la conformité
##G
##H
(voir section 4.2.13)
## Plan de mise en œuvre et de migration
E, F
##F
(voir section 4.2.14)
## Modèle de gouvernance de mise en œuvre F
G, H (voir section 4.2.15)
## Modèle organisationnel pour l'entreprise préliminaire
Préliminaires, A, B, C, D, E, F, G, H, Architecture (voir section 4.2.16)
## Gestion des exigences
## Demande de travaux d'architecture
Préliminaire, F, H A, G (voir section 4.2.17)
## Évaluation de l'impact des exigences
## Gestion des exigences Gestion des exigences
(voir section 4.2.18)
## Éléments de base de la solution
##G
A, B, C, D, E, F, G (voir section 4.2.19)
## Déclaration des travaux d'architecture
A, B, C, D, E, F, G, HB, C, D, E, F, G, H,
## Gestion des exigences
(voir section 4.2.20)
## Cadre d'architecture sur mesure
Préliminaire, A Préliminaire, A, B, C, D, E, F, G, H, (voir section 4.2.21)
## Gestion des exigences

## Descriptions des livrables

Les sections suivantes fournissent des exemples de descriptions de livrables (deliverables) référencés dans l'ADM.

Notez qu’il n’est pas nécessaire que tout le contenu décrit ici soit contenu dans un livrable (deliverable) particulier. Il est plutôt recommandé d’utiliser des références externes lorsque cela est possible ; par exemple, les plans stratégiques d'une entreprise ne doivent pas être copiés dans une demande de travaux d'architecture, mais plutôt le titre des plans stratégiques doit être référencé.

De plus, il n’est pas suggéré que ces descriptions soient suivies à la lettre. Cependant, chaque élément doit être examiné avec attention ; ignorer tout élément d’entrée ou de sortie peut entraîner des problèmes en aval.

### Tableau 1 (page 74)

| livrable (deliverable) | Sortie de... | Entrée dans... |
| --- | --- | --- |
| (voir section 4.2.9) |  |  |
| Évaluation des capacités (voir section 4.2.10) | A, E | B, C, D, E, F |
| Demande de modification (voir section 4.2.11) | F, G, H | - |
| Plan de communication (voir section 4.2.12) | Un | B, C, D, E, F |
| Évaluation de la conformité (voir section 4.2.13) | G | H |
| Plan de mise en œuvre et de migration (voir section 4.2.14) | E, F | F |
| Modèle de gouvernance (governance) de mise en œuvre (voir section 4.2.15) | F | G, H |
| Modèle organisationnel pour l'architecture d'entreprise (voir section 4.2.16) | Préliminaire | Préliminaires, A, B, C, D, E, F, G, H, Gestion des exigences (requirements) |
| Demande de travaux d'architecture (voir section 4.2.17) | Préliminaire, F, H | A, G |
| Analyse d'impact des exigences (voir section 4.2.18) | Gestion des exigences (requirements) | Gestion des exigences (requirements) |
| Éléments constitutifs de la solution (voir section 4.2.19) | G | A, B, C, D, E, F, G |
| Énoncé des travaux d'architecture (voir section 4.2.20) | A, B, C, D, E, F, G, H | B, C, D, E, F, G, H, Gestion des exigences (requirements) |
| Cadre d'architecture sur mesure (voir section 4.2.21) | Préliminaire, A | Préliminaires, A, B, C, D, E, F, G, H, Gestion des exigences (requirements) |

## Livrables d'architecture
## Descriptions des livrables

## Blocs de construction d'architecture

Documentation d'architecture et modèles du référentiel d'architecture (architecture repository) de l'entreprise ; voir le chapitre 5.

## Contrat d'Architecture

## Objectif

Les contrats d'architecture sont des accords conjoints entre les partenaires de développement et les sponsors sur les livrables (deliverables), la qualité et l'adéquation à l'usage d'une architecture. La mise en œuvre réussie de ces accords sera assurée grâce à une gouvernance (governance) d'architecture efficace (voir la norme TOGAF - Capacité et gouvernance (governance) de l'architecture d'entreprise). En mettant en œuvre une approche gouvernée de la gestion des contrats, les éléments suivants seront assurés :

■Un système de surveillance continue pour vérifier l'intégrité, les changements, la prise de décision et l'audit de toutes les activités liées à l'architecture au sein de l'organisation

■Adhésion aux principes, normes et exigences (requirements) des architectures existantes ou en développement

■Identification des risques dans tous les aspects du développement et de la mise en œuvre de la ou des architectures couvrant le développement interne par rapport aux normes, politiques, technologies et produits acceptés ainsi que les aspects opérationnels des architectures afin que l'organisation puisse poursuivre ses activités dans un environnement résilient.

■Un ensemble de processus et de pratiques qui garantissent la responsabilisation, la responsabilité et la discipline en ce qui concerne le développement et l'utilisation de tous les artefacts (artifacts) architecturaux

■Une compréhension formelle de l'organisation de gouvernance (governance) responsable du contrat, de son niveau d'autorité et de la portée de l'architecture sous la gouvernance (governance) de cet organisme

## Contenu

Le contenu typique d’un contrat de conception et de développement d’architecture est :

■Introduction et contexte

■La nature de l'accord

■Portée de l'architecture

■Architecture et principes et exigences (requirements) stratégiques

■exigences (requirements) de conformité

■Processus et rôles de développement et de gestion de l'architecture

■Mesures d'architecture cible

■Phases définies des livrables (deliverables)

■Plan de travail commun priorisé

■Fenêtre(s) horaire(s)

■ Livraison d'architecture et indicateurs commerciaux

## Descriptions des livrables
## Livrables d'architecture

Le contenu typique d'un contrat d'architecture d'utilisateurs métier est :

■Introduction et contexte

■La nature de l'accord

■Portée

■exigences (requirements) stratégiques

■exigences (requirements) de conformité

■Adopteurs de l'architecture

■Fenêtre horaire

■Mesures commerciales d'architecture

■Architecture de service (inclut un accord de niveau de service (SLA))

Pour plus de détails sur l'utilisation des contrats d'architecture, consultez la norme TOGAF - Capacité et gouvernance (governance) de l'architecture d'entreprise.

## Document de définition de l'architecture

## Objectif

Le document de définition de l'architecture est le conteneur livrable (deliverable) pour les principaux artefacts (artifacts) architecturaux créés au cours d'un projet et pour les informations connexes importantes. Le document de définition de l'architecture couvre tous les domaines de l'architecture (métier, données, applications et technologie) et examine également tous les états pertinents de l'architecture (référence, transition et cible).

Une architecture de transition montre l'entreprise à un état architectural significatif entre les architectures de référence et cible. Les architectures de transition sont utilisées pour décrire les architectures cibles de transition nécessaires à la réalisation efficace de l'architecture cible.

Le Document de Définition de l’Architecture accompagne la Spécification des exigences (requirements) de l’Architecture, avec un objectif complémentaire :

■Le document de définition de l'architecture fournit une vue qualitative de la solution et vise à communiquer l'intention des architectes

■La spécification des exigences (requirements) d'architecture fournit une vue quantitative de la solution, indiquant des critères mesurables qui doivent être respectés lors de la mise en œuvre de l'architecture.

## Contenu

Le contenu typique d'un document de définition d'architecture est :

■Portée

■Buts, objectifs et contraintes

■Principes d'architecture

■Architecture de base

## Livrables d'architecture
## Descriptions des livrables

■Modèles d'architecture (pour chaque état à modéliser) :

- Modèles d'architecture d'entreprise

- Modèles d'architecture de données

- Modèles d'architecture d'applications

- Modèles d'architecture technologique

■Raison d'être et justification de l'approche architecturale

■Mappage au référentiel d'architecture (architecture repository) :

- Cartographie du paysage architectural

- Mappage avec des modèles de référence

- Cartographie aux normes

- Évaluation de la réutilisation

■Analyse des écarts

■Analyse d'impact

■Architecture de transition :

- Définition des états de transition

- Architecture métier pour chaque état de transition

- Architecture des données pour chaque état de transition

- Architecture d'application pour chaque état de transition

- Architecture technologique pour chaque état de transition

## Principes d'architecture

## Objectif

Les principes sont des règles et lignes directrices générales, destinées à être durables et rarement modifiées, qui informent et soutiennent la manière dont une organisation entreprend de remplir sa mission.

À leur tour, les principes peuvent n’être qu’un élément d’un ensemble structuré d’idées qui définissent et guident collectivement l’organisation, depuis les valeurs jusqu’aux actions et résultats.

## Contenu

Consultez la norme TOGAF - Techniques ADM pour obtenir des lignes directrices et un ensemble détaillé de principes d'architecture génériques, notamment :

■Principes commerciaux (voir le Standard TOGAF - Techniques ADM)

■Principes des données (voir le Standard TOGAF - Techniques ADM)

■Principes d'application (voir le Standard TOGAF - Techniques ADM)

■Principes technologiques (voir le Standard TOGAF - Techniques ADM)

## Descriptions des livrables
## Livrables d'architecture

## Dépôt d'architecture

## Objectif

Le référentiel d'architecture (architecture repository) sert de zone de stockage pour tous les projets liés à l'architecture au sein de l'entreprise. Le référentiel permet aux projets de gérer leurs livrables (deliverables), de localiser les actifs réutilisables et de publier les résultats aux parties prenantes et autres parties intéressées.

## Contenu

Voir le chapitre 7 pour une description détaillée du contenu d'un référentiel d'architecture (architecture repository).

## Spécification des exigences d'architecture

## Objectif

La spécification des exigences (requirements) d'architecture fournit un ensemble d'énoncés quantitatifs qui décrivent ce qu'un projet de mise en œuvre doit faire pour se conformer à l'architecture. Un
## La spécification des exigences d'architecture sera généralement destinée à m
un élément majeur d’un contrat de mise en œuvre ou d’un contrat pour une définition d’architecture plus détaillée.

Comme mentionné ci-dessus, la spécification des exigences (requirements) d'architecture accompagne le document de définition de l'architecture, avec un objectif complémentaire :

■Le document de définition de l'architecture fournit une vue qualitative de la solution et vise à communiquer l'intention de l'architecte

■La spécification des exigences (requirements) d'architecture fournit une vue quantitative de la solution, indiquant des critères mesurables qui doivent être respectés lors de la mise en œuvre de l'architecture.

## Contenu

Le contenu typique d’une spécification des exigences (requirements) d’architecture est :

■Mesures de réussite

■exigences (requirements) architecturales

■Contrats de services aux entreprises

■Contrats de services applicatifs

■Directives de mise en œuvre

■Spécifications de mise en œuvre

■Normes de mise en œuvre

■exigences (requirements) d'interopérabilité

■exigences (requirements) en matière de gestion des services informatiques

■Contraintes

■Hypothèses

## Livrables d'architecture
## Descriptions des livrables

## Feuille de route architecturale

## Objectif

La feuille de route de l'architecture répertorie les lots de travaux individuels qui réaliseront l'architecture cible et les présente sur un calendrier pour montrer la progression de l'architecture de base à l'architecture cible. La feuille de route de l'architecture met en évidence la valeur commerciale de chaque lot de travaux à chaque étape. Les architectures de transition nécessaires pour réaliser efficacement l'architecture cible sont identifiées comme des étapes intermédiaires. La feuille de route de l'architecture est développée progressivement tout au long des phases E et F et éclairée par des éléments de feuille de route facilement identifiables des phases B, C et D au sein de l'ADM.

## Contenu

Le contenu typique d’une feuille de route d’architecture est :

■Portefeuille de lots de travaux :

- Description du lot de travaux (nom, description, objectifs, livrables (deliverables))

- exigences (requirements) fonctionnelles

- Dépendances

- Relation à l'opportunité

- Relation avec le document de définition de l'architecture et les exigences (requirements) de l'architecture
## Spécification

- Valeur commerciale

■Catalogue de facteurs de mise en œuvre, comprenant :

- Risques

- Problèmes

- Hypothèses

- Dépendances

- Actions

- Entrées

■Matrice consolidée des lacunes, des solutions et des dépendances, comprenant :

- Domaine Architecture

- Écart

- Solutions potentielles

- Dépendances

■Toutes les architectures de transition

■Recommandations de mise en œuvre :

- Critères et mesures d'efficacité des projets

## Descriptions des livrables
## Livrables d'architecture

- Risques et enjeux

- Éléments de base de la solution

## Vision architecturale

## Objectif

La vision de l'architecture est créée dès le début du cycle ADM. Il fournit un résumé des changements apportés à l'entreprise qui découleront d'un déploiement réussi de l'architecture cible. L’objectif de la vision de l’architecture est de fournir aux principales parties prenantes un résultat formellement convenu. Un accord précoce sur le résultat permet aux architectes de se concentrer sur les détails nécessaires pour valider la faisabilité. Fournir une vision de l'architecture soutient également la communication avec les parties prenantes en fournissant une version résumée de la définition complète de l'architecture.

## Contenu

Les contenus typiques d’une vision d’architecture sont :

■Description du problème :

- Les parties prenantes et leurs préoccupations

- Liste des problèmes/scénarios à résoudre

■Objectif de l'énoncé des travaux d'architecture

■Vues récapitulatives nécessaires à la demande de travaux d'architecture et aux projets d'architectures commerciales, de données, d'applications et technologiques créés ; comprenant généralement :

- Diagramme de la chaîne de valeur

- Diagramme de concept de solution

■exigences (requirements) cartographiées

■Référence au projet de document de définition de l'architecture

Principes commerciaux, objectifs commerciaux et moteurs commerciaux

## Objectif

Les principes commerciaux, les objectifs commerciaux et les moteurs commerciaux fournissent un contexte pour le travail d'architecture, en décrivant les besoins et les méthodes de travail employées par l'entreprise. De nombreux facteurs qui échappent à la considération de la discipline de l’architecture peuvent néanmoins avoir des implications significatives sur la manière dont l’architecture est développée.

## Contenu

Le contenu et la structure du contexte commercial de l'architecture sont susceptibles de varier considérablement d'une organisation à l'autre.

## Livrables d'architecture
## Descriptions des livrables

4.2.10 Évaluation des capacités

## Objectif

Avant de se lancer dans une définition détaillée de l’architecture, il est utile de comprendre le niveau de capacité de base et cible de l’entreprise.
## Cette évaluation des capacités peut être
examiné à plusieurs niveaux :

■Quel est le niveau de capacité de l'entreprise dans son ensemble ? Où l’entreprise souhaite-t-elle augmenter ou optimiser ses capacités ? Quels sont les domaines d’intervention architecturaux qui soutiendront le développement souhaité de l’entreprise ?

■Quelle est la capacité ou le niveau de maturité de la fonction informatique au sein de l'entreprise ? Quelles sont les implications probables de la conduite du projet d’architecture en termes de gouvernance (governance) de conception, de gouvernance (governance) opérationnelle, de compétences et de structure organisationnelle ? Quel est le style, le niveau de formalité et la quantité de détails appropriés pour que le projet d'architecture s'adapte à la culture et aux capacités de l'organisation informatique ?

■Quelles sont les capacités et la maturité de la fonction architecture au sein de l'entreprise ? Quels sont les atouts architecturaux existants actuellement ? Sont-ils entretenus et précis ? Quelles normes et modèles de référence faut-il considérer ? Y aura-t-il probablement des opportunités de créer des actifs réutilisables pendant le projet d’architecture ?

■Lorsqu'il existe des lacunes en matière de capacités, dans quelle mesure l'entreprise est-elle prête à se transformer afin d'atteindre la capacité cible ? Quels sont les risques de transformation, les barrières culturelles et autres considérations à aborder au-delà du déficit de capacités de base ?

## Contenu

Le contenu typique d’une évaluation des capacités est :

■Évaluation des capacités commerciales, comprenant :

- Capacités de l'entreprise

- Évaluation de l'état de référence du niveau de performance de chaque capacité

- Aspiration de l'état futur pour le niveau de performance de chaque capacité

- Évaluation de l'état de référence de la façon dont chaque capacité est réalisée

- Aspiration de l'état futur sur la manière dont chaque capacité devrait être réalisée

- Évaluation des impacts probables sur l'organisation de l'entreprise résultant de la
déploiement réussi de l'architecture cible

■Évaluation des capacités informatiques, comprenant :

- Niveau de maturité de base et cible du processus de changement

- Niveau de maturité de base et cible des processus opérationnels

- Capacité de base et évaluation des capacités

- Évaluation des impacts probables sur l'organisation informatique résultant du succès
déploiement de l'architecture cible

## Descriptions des livrables
## Livrables d'architecture

■Évaluation de la maturité de l'architecture, comprenant :

- Processus de gouvernance (governance) de l'architecture, organisation, rôles et responsabilités

- Bilan des compétences en architecture

- Étendue, profondeur et qualité de la définition du paysage avec l'Architecture Repository

- Étendue, profondeur et qualité de la définition des standards avec l'Architecture Repository

- Étendue, profondeur et qualité de la définition du modèle de référence avec l'Architecture
## Dépôt y

- Évaluation du potentiel de réutilisation

■Évaluation de l'état de préparation à la transformation de l'entreprise, comprenant :

- Facteurs de préparation

- Vision pour chaque facteur de préparation

- Notes de préparation actuelles et cibles

- Risques liés à la préparation

4.2.11 Demande de modification

## Objectif

Au cours de la mise en œuvre d'une architecture, à mesure que de nouveaux faits sont connus, il est possible que la définition et les exigences (requirements) originales de l'architecture ne soient pas adaptées ou ne soient pas suffisantes pour achever la mise en œuvre d'une solution. Dans ces circonstances, il est nécessaire que les projets de mise en œuvre s'écartent de l'approche architecturale suggérée ou demandent des extensions de portée. De plus, des facteurs externes – tels que les facteurs de marché, les changements de stratégie commerciale et les nouvelles opportunités technologiques – peuvent ouvrir la voie à des opportunités d’extension et d’affinement de l’architecture.

Dans ces circonstances, une demande de modification peut être soumise afin de lancer un autre cycle de travaux d'architecture.

## Contenu

Le contenu typique d’une demande de modification est :

■Description du changement proposé

■Justification du changement proposé

■Évaluation de l'impact du changement proposé, comprenant :

- Référence à des exigences (requirements) spécifiques

- Priorité des parties prenantes concernant les exigences (requirements) à ce jour

- Phases à revoir

- Phase de pilotage des besoins préalables à l'itisation

- Résultats des investigations de phase et priorités révisées

## Livrables d'architecture
## Descriptions des livrables

- Recommandations sur la gestion des exigences (requirements)

■Numéro de référence du référentiel

4.2.12 Plan de communication

## Objectif

Les architectures d’entreprise contiennent de grands volumes d’informations complexes et interdépendantes. La communication efficace d’informations ciblées aux bonnes parties prenantes et au bon moment est un CSF pour l’architecture d’entreprise. L'élaboration d'un plan de communication pour l'architecture permet que cette communication soit effectuée dans le cadre d'un processus planifié et géré.

## Contenu

Le contenu typique d'un plan de communication est :

■Identification des parties prenantes et regroupement par besoins de communication

■Identification des besoins de communication, des messages clés en relation avec la vision de l'architecture, des risques de communication et des CSF

■Identification des mécanismes qui seront utilisés pour communiquer avec les parties prenantes et permettre l'accès aux informations sur l'architecture, tels que les réunions, les newsletters, les référentiels, etc.

■Identification d'un calendrier de communication, montrant quelles communications auront lieu avec quels groupes de parties prenantes, à quelle heure et à quel endroit

4.2.13 Évaluation de la conformité

## Objectif

Une fois qu'une architecture a été définie, il est nécessaire de la régir par la mise en œuvre pour garantir que la vision originale de l'architecture est correctement réalisée et que tous les enseignements tirés de la mise en œuvre sont réinjectés dans le processus d'architecture. Les examens périodiques de conformité des projets de mise en œuvre fournissent un mécanisme permettant d'examiner les progrès du projet et de garantir que la conception et la mise en œuvre se déroulent conformément aux objectifs stratégiques et architecturaux.

## Contenu

Le contenu typique d’une évaluation de conformité est :

■Vue d'ensemble de l'avancement et de l'état du projet

■Vue générale de l'architecture/conception du projet

■Listes de contrôle d'architecture complétées :

- Liste de contrôle du matériel et du système d'exploitation

- Liste de contrôle des services logiciels et middleware

- Listes de contrôle des candidatures

## Descriptions des livrables
## Livrables d'architecture

- Listes de contrôle pour la gestion de l'information

- Listes de contrôle de sécurité

- Listes de contrôle de gestion du système

- Listes de contrôle d'ingénierie système

- Checklists de méthodes et d'outils

4.2.14 Plan de mise en œuvre et de migration

## Objectif

Le plan de mise en œuvre et de migration fournit un calendrier des projets qui réaliseront l'architecture cible. Le plan de mise en œuvre et de migration comprend des projets exécutables regroupés en portefeuilles et programmes gérés. La stratégie de mise en œuvre et de migration identifiant l’approche du changement est un élément clé du plan de mise en œuvre et de migration.

## Contenu

Le contenu typique d’un plan de mise en œuvre et de migration est :

■Stratégie de mise en œuvre et de migration :

- Orientation stratégique de mise en œuvre

- Approche séquentielle de mise en œuvre

■Répartition des projets et du portefeuille de mise en œuvre :

- Répartition des lots de travaux par projet et portefeuille

- Capacités délivrées par les projets

- Jalons et calendrier

- Structure de répartition du travail

- Peut inclure un impact sur le portefeuille, le programme et les projets existants

Il peut contenir :

■Chartes de projets :

- Lots de travaux inclus

- Valeur commerciale

- Risques, enjeux, hypothèses, dépendances

- Besoins en ressources et coûts

- Avantages de la migration, déterminés (y compris la mise en correspondance avec les exigences (requirements) de l'entreprise)

- Coûts estimés des options de migration

## Livrables d'architecture
## Descriptions des livrables

4.2.15 Modèle de gouvernance (governance) de mise en œuvre

## Objectif

Une fois qu'une architecture a été définie, il est nécessaire de planifier la manière dont l'architecture de transition qui met en œuvre l'architecture sera régie tout au long de la mise en œuvre. Au sein des organisations qui ont établi des fonctions d'architecture, il est probable qu'un cadre de gouvernance (governance) soit déjà en place, mais des processus, organisations, rôles, responsabilités et mesures spécifiques devront peut-être être définis projet par projet.

Le modèle de gouvernance (governance) de mise en œuvre garantit qu'un projet en cours de mise en œuvre passe également en douceur à une gouvernance (governance) d'architecture appropriée.

## Contenu

Le contenu typique d’un modèle de gouvernance (governance) de mise en œuvre est :

■Processus de gouvernance (governance)

■Structure organisationnelle de gouvernance (governance)

■Rôles et responsabilités en matière de gouvernance (governance)

■Points de contrôle de la gouvernance (governance) et critères de réussite/échec

4.2.16 Modèle organisationnel pour l'architecture d'entreprise

## Objectif

Pour qu’un cadre d’architecture soit utilisé avec succès, il doit être soutenu par une organisation, des rôles et des responsabilités appropriés au sein de l’entreprise. La définition des frontières entre les différents praticiens de l'architecture d'entreprise et les relations de gouvernance (governance) qui traversent ces frontières sont particulièrement importantes.

## Contenu

Le contenu typique d'un modèle organisationnel pour l'architecture d'entreprise est :

■Périmètre des organisations impactées

■Évaluation de la maturité, lacunes et approche de résolution

■Rôles et responsabilités des équipes d'architecture

■Contraintes sur le travail d'architecture

■exigences (requirements) budgétaires

■gouvernance (governance) et stratégie d'accompagnement

## Descriptions des livrables
## Livrables d'architecture

4.2.17 Demande de travaux d'architecture d'arc

## Objectif

Il s'agit d'un document envoyé par l'organisation sponsor à l'organisation d'architecture pour déclencher le début d'un cycle de développement d'architecture. Les demandes de travaux d'architecture peuvent être créées à la suite de la phase préliminaire, à la suite de demandes de changement d'architecture approuvées, ou de termes de référence pour des travaux d'architecture ou à partir d'une planification de migration.

En général, toutes les informations contenues dans ce document doivent être de niveau élevé.

## Contenu

Les demandes de travaux d'architecture comprennent généralement :

■Sponsors de l'organisation

■Déclaration de mission de l'organisation

■Objectifs commerciaux (et changements)

■Plans stratégiques de l'entreprise

■Délais

■Changements dans l'environnement des affaires

■Contraintes organisationnelles

■Informations budgétaires, contraintes financières

■Contraintes externes, contraintes métiers

■Description du système d'entreprise actuel

■Architecture actuelle/description du système informatique

■Description de l'organisation en développement

■Description des ressources disponibles pour l'organisation en développement

4.2.18 Évaluation de l'impact des exigences (requirements)

## Objectif

Tout au long de l’ADM, de nouvelles informations sont collectées concernant une architecture. Au fur et à mesure que ces informations sont recueillies, de nouveaux faits peuvent apparaître et invalider des aspects existants de l’architecture. Une évaluation de l'impact des exigences (requirements) évalue les exigences (requirements) et spécifications actuelles de l'architecture afin d'identifier les changements qui devraient être apportés et les implications de ces changements.

## Contenu

Le contenu typique d’une évaluation d’impact des exigences (requirements) est :

■Référence à des exigences (requirements) spécifiques

■Priorité des parties prenantes par rapport aux exigences (requirements) à ce jour

■Phases à revoir

## Livrables d'architecture
## Descriptions des livrables

■Phase pour diriger les exigences (requirements) avant l'itisation

■Résultats des enquêtes de phase et priorités révisées

■Recommandations sur la gestion des exigences (requirements)

■Numéro de référence du référentiel

4.2.19 Éléments constitutifs de la solution

Éléments de base spécifiques à la mise en œuvre issus du référentiel d'architecture (architecture repository) de l'entreprise ; voir le chapitre 5.

4.2.20 Énoncé des travaux d'architecture

## Objectif

L'énoncé des travaux d'architecture définit la portée et l'approche qui seront utilisées pour mener à bien un cycle de développement d'architecture. L'énoncé des travaux d'architecture est généralement le document par rapport auquel l'exécution réussie du projet d'architecture sera mesurée et peut constituer la base d'un accord contractuel entre le fournisseur et le consommateur de services d'architecture.

## Contenu

Le contenu typique d'une déclaration de travail d'architecture est :

■Titre

■Demande de projet d'architecture et historique

■Description et portée du projet d'architecture

■Vue générale d'Architecture Vision

■Procédures spécifiques de changement de périmètre

■Rôles, responsabilités et livrables (deliverables)

■Critères et procédures d'acceptation

■ Plan et calendrier du projet d'architecture

■Approbations

## Descriptions des livrables
## Livrables d'architecture

4.2.21 Cadre d'architecture personnalisé

## Objectif

Le framework TOGAF fournit une norme industrielle pour l'architecture qui peut être utilisée dans une grande variété d'organisations. Cependant, avant que le cadre TOGAF puisse être utilisé efficacement dans un projet d'architecture, une adaptation à deux niveaux est nécessaire.

Premièrement, il est nécessaire d'adapter le modèle TOGAF à l'intégration dans l'entreprise. Cette personnalisation comprendra l'intégration avec les cadres de gestion, la personnalisation de la terminologie, le développement de styles de présentation, la sélection, la configuration et le déploiement d'outils d'architecture, etc. La formalité et le détail de tout cadre adopté doivent également s'aligner sur d'autres facteurs contextuels de l'entreprise, tels que la culture, les parties prenantes, les modèles commerciaux pour l'architecture d'entreprise et le niveau existant de capacité d'architecture.

Une fois que le cadre a été adapté à l'entreprise, une adaptation supplémentaire est nécessaire afin d'adapter le cadre au projet d'architecture spécifique. L'adaptation à ce niveau permettra de sélectionner les livrables (deliverables) et les artefacts (artifacts) appropriés pour répondre aux besoins du projet et des parties prenantes.

Consultez la norme TOGAF - Méthode de développement d'architecture pour plus d'informations lors de la sélection et de l'adaptation du cadre d'architecture.

## Contenu

Le contenu typique d'un cadre d'architecture sur mesure est :

■Méthode d'architecture sur mesure

■Contenu d'architecture sur mesure (livrables (deliverables) et artefacts (artifacts))

■Outils configurés et déployés

■Interfaces avec les modèles de gouvernance (governance) et autres cadres :

- Planification des activités de l'entreprise

-Architecture d'entreprise

- Portefeuille, Programme, Gestion de Projet

- Développement/Ingénierie du système

- Opérations (Services)

Ce chapitre explique le concept de blocs de construction.

## Aperçu

Cette section est destinée à expliquer et à illustrer le concept d’éléments constitutifs en architecture.

Suite à cet aperçu, il y a deux parties principales :

■Introduction aux Building Blocks (voir Section 5.2), aborde les concepts généraux des Building Blocks et explique les différences entre les ABB et les SBB.

■ Les blocs de construction et l'ADM (voir Section 5.3), résume les étapes auxquelles la conception et la spécification des blocs de construction se produisent au sein de l'ADM TOGAF.

## Introduction aux blocs de construction

Cette section est une introduction au concept de blocs de construction.

## Aperçu

Cette section décrit les caractéristiques des blocs de construction. L'utilisation des éléments de base dans l'ADM est décrite séparément à la section 5.3.

## Caractéristiques génériques

Les éléments constitutifs ont les caractéristiques génériques suivantes :

■Un élément de base est un ensemble de fonctionnalités définies pour répondre aux besoins commerciaux de l'ensemble d'une organisation.

■Un bloc de construction a normalement un type qui correspond au métamodèle (tel qu'un acteur, un service métier, une application ou une entité de données).

■Un élément de base a une limite définie et est généralement reconnaissable comme « une chose » par les experts du domaine.

■Un bloc de construction peut interagir avec d'autres blocs de construction interdépendants.

■Un bon élément de base présente les caractéristiques suivantes :

- Il prend en compte la mise en œuvre et l'utilisation, et évolue pour exploiter la technologie et
normes

## Introduction aux blocs de construction
## Blocs de construction

- Il peut être assemblé à partir d'autres éléments de construction

- Il peut s'agir d'un sous-ensemble d'autres éléments constitutifs

- Idéalement, un élément de construction est réutilisable et remplaçable, et bien spécifié

Les limites et les spécifications d'un élément de base doivent être vaguement liées à sa mise en œuvre ; c'est-à-dire qu'il devrait être possible de réaliser un élément de construction de plusieurs manières différentes sans affecter les limites ou les spécifications de l'élément de construction. La manière dont les actifs et les capacités sont assemblés en éléments de base variera considérablement selon les architectures individuelles. Chaque organisation doit décider elle-même quelle disposition des éléments de base lui convient le mieux. Un bon choix d'éléments de base peut conduire à des améliorations de l'intégration des systèmes existants, de l'interopérabilité et de la flexibilité dans la création de nouveaux systèmes et applications.

Les systèmes sont construits à partir de collections de blocs de construction, de sorte que la plupart des blocs de construction doivent interagir avec d’autres blocs de construction. Partout où cela est vrai, il est important que les interfaces d'un bloc de construction soient publiées et raisonnablement stables.

Les éléments constitutifs peuvent être définis à différents niveaux de détail, en fonction du stade de développement de l'architecture atteint.

Par exemple, à un stade précoce, un élément de base peut simplement consister en un nom ou une description générale. Ultérieurement, un élément de base peut être décomposé en plusieurs éléments de base et peut être accompagné d'une spécification complète.

Le niveau de détail auquel un élément de base doit être spécifié dépend des objectifs de l'architecture et, dans certains cas, moins de détails peuvent avoir une plus grande valeur (par exemple, lors de la présentation des capacités d'une entreprise, une seule image claire et concise a plus de valeur qu'une spécification dense de 100 pages).

L'Object Management Group® (OMG®) a développé une norme pour la spécification des actifs réutilisables (RAS)1, qui fournit un bon exemple de la façon dont les éléments de base peuvent être formellement décrits et gérés.

## Blocs de construction d'architecture

Les éléments constitutifs de l'architecture (ABB) se rapportent au continuum de l'architecture (voir la section 6.4.1) et sont définis ou sélectionnés à la suite de l'application de l'ADM.

## Caractéristiques

ABB :

■Capturer les exigences (requirements) de l'architecture ; par exemple, les exigences (requirements) commerciales, de données, d'applications et de technologie

■ Diriger et guider le développement des CFF

1. Reportez-vous à www.omg.org/spec/RAS.

### Liens (page 90)

- [http://www.omg.org/spec/RAS/](http://www.omg.org/spec/RAS/)

## Blocs de construction
## Introduction aux blocs de construction

## Contenu de la spécification

Les spécifications ABB comprennent au minimum les éléments suivants :

■Fonctionnalités et attributs fondamentaux : sémantiques, sans ambiguïté, y compris capacité de sécurité et facilité de gestion

■Interfaces : jeu choisi, fourni

■Interopérabilité et relation avec d'autres éléments constitutifs

■Blocs de construction dépendants avec fonctionnalités requises et interfaces utilisateur nommées

■Map aux entités et politiques commerciales/organisationnelles

## Éléments de base de la solution

Les éléments constitutifs de solutions (SBB) se rapportent au continuum de solutions (voir la section 6.4.2) et peuvent être soit achetés, soit développés.

## Caractéristiques

CFF :

■Définir quels produits et composants mettront en œuvre la fonctionnalité

■Définir la mise en œuvre

■Répondre aux exigences (requirements) de l'entreprise

■Sont conscients du produit ou du fournisseur

## Contenu de la spécification

Les spécifications des CFF comprennent au minimum les éléments suivants :

■Fonctionnalités et attributs spécifiques

■Interfaces ; l'ensemble implémenté

■ SBB requis utilisés avec les fonctionnalités requises et les noms des interfaces utilisées

■Mappage des SBB à la topologie informatique et aux politiques opérationnelles

■Spécifications des attributs partagés dans l'environnement (à ne pas confondre avec les fonctionnalités) tels que la sécurité, la gérabilité, la localisabilité, l'évolutivité

■Performance, configurabilité

■ Pilotes et contraintes de conception, y compris l'architecture physique

■Relations entre CFF et ABB

## Les éléments de base et l'ADM
## Blocs de construction

## Les éléments de base et l'ADM

## Principes de base

Cette section se concentre sur l’utilisation des éléments de base dans l’ADM. Les considérations générales et les caractéristiques des éléments constitutifs sont décrites à la section 5.2.

## Éléments constitutifs de la conception architecturale

Une architecture est un ensemble de blocs de construction représentés dans un modèle architectural et une spécification de la manière dont ces blocs de construction sont connectés pour répondre aux exigences (requirements) globales de l'entreprise.

Les différents éléments constitutifs d'une architecture précisent la portée et l'approche qui seront utilisées pour résoudre un problème métier spécifique.

Certains principes généraux sous-tendent l’utilisation de blocs de construction dans la conception d’architectures spécifiques :

■Une architecture doit uniquement contenir des éléments de base pertinents pour le problème métier que l'architecture tente de résoudre.

■Les éléments constitutifs peuvent avoir des relations complexes les uns avec les autres

Un bloc de construction peut prendre en charge plusieurs blocs de construction ou peut prendre en charge partiellement un seul bloc de construction (par exemple, le service métier de « traitement des réclamations » serait pris en charge par de nombreuses entités de données et éventuellement par plusieurs composants d'application).

■Les éléments constitutifs doivent être conformes aux normes pertinentes à leur type, aux principes de l'entreprise et aux normes de l'entreprise.

## Conception de blocs de construction

Le processus d'identification des éléments constitutifs consiste à rechercher des ensembles de capacités ou d'actifs qui interagissent les uns avec les autres, puis à les rassembler ou à les différencier :

■Considérez trois classes de blocs de construction :

- Blocs de construction réutilisables, tels que les éléments hérités

- Des éléments de base devant faire l'objet de développement, comme de nouvelles applications

- Les blocs de construction devant faire l'objet d'un achat ; c'est-à-dire, commercial disponible sur étagère (COTS)
candidatures

■Utilisez le niveau d'intégration souhaité pour lier ou combiner des fonctions en blocs de construction ; par exemple, les éléments hérités pourraient être traités comme de grands éléments de base pour éviter de les diviser

Dans les premières étapes et lors des visites au plus haut niveau de l’entreprise, les éléments constitutifs restent souvent une définition large de l’intégration. C'est au cours de ces exercices que les définitions des services peuvent souvent être mieux visualisées. À mesure que les considérations de mise en œuvre sont abordées, des vues plus détaillées des éléments constitutifs peuvent souvent être utilisées pour aborder les décisions de mise en œuvre, se concentrer sur les décisions stratégiques critiques ou aider à évaluer la valeur et l'impact futur de la communauté et de la réutilisabilité.

## Blocs de construction
## Les éléments de base et l'ADM

## Processus de spécification des éléments de base dans l'ADM

Le processus de définition des éléments de base se déroule progressivement au fur et à mesure du suivi de l'ADM, principalement dans les phases A, B, C et D. Il s'agit d'un processus évolutif et itératif car, à mesure que la définition progresse, des informations détaillées sur la fonctionnalité requise, les contraintes imposées à l'architecture et la disponibilité des produits peuvent affecter le choix et le contenu des éléments de base.

Les phases et étapes clés de l'ADM au cours desquelles les éléments de base sont élaborés et spécifiés sont résumées dans la figure 5-1. Le travail principal de ces étapes consiste à identifier les ABB nécessaires pour atteindre les buts et objectifs commerciaux. L'ensemble sélectionné d'ABB est ensuite affiné au cours d'un processus itératif pour arriver à un ensemble de SBB qui peuvent être achetés dans le commerce ou développés sur mesure.

B. Architecture métier C. Architecture des données/applications D. Architecture technologique Étape 1 : Sélectionner les modèles de référence, les points de vue et les outils Étape 2 : Développer la description de l'architecture de base

A. Vision de l'architecture • Modèle de haut niveau des éléments de base candidats

Modèle de haut niveau de blocs de construction existants, réutilisant les définitions du référentiel d'architecture (architecture repository) là où elles sont disponibles

•

Étape 3 : Développer la description de l’architecture cible

## Développer une vue des éléments de base requis via le
création de catalogues, matrices et schémas de l'architecture
## Documentez entièrement chaque élément de base
## Documenter la justification des décisions fondamentales dans
document d'architecture Identifier les blocs de construction concernés, en les comparant à une bibliothèque de blocs de construction au sein de l'architecture.
## Référentiel et réutilisation le cas échéant
Si nécessaire, définir de nouveaux éléments de base Sélectionner des normes pour chaque élément de base, en réutilisant autant que possible les modèles de référence sélectionnés dans le document du continuum d'architecture (architecture continuum), la correspondance finale des éléments de base avec le
## Paysage architectural
À partir des éléments de base sélectionnés, identifiez ceux qui pourraient être réutilisés et publiez-les en tant que normes ou modèles de référence via le référentiel d'architecture (architecture repository).

•

A.
##Architecture
##Vision
H.
##Architecture
## Changement
## Gestion

• •

B.
## Affaires
##Architecture

•

• •

C.
## Informations
## Systèmes
## Architectures

G.
## Implémentation
## Gouvernance

## Exigences
## Gestion

•

•

Étape 4 : Effectuer une analyse des écarts

F.
## Migration
## Planification

D.
## Technologie
##Architecture

## Identifier les éléments constitutifs reportés
identifier les éléments de base éliminés
## Identifier de nouveaux éléments de base
## Identifier les lacunes et déterminer l'approche de réalisation
(par exemple, à développer ou à acquérir)

• • Je • •

E.
## Opportunités
et
##Solutions

Étape 5 : Définir les composants de la feuille de route candidate Étape 6 : Résoudre les impacts dans le paysage architectural Étape 7 : Examen formel par les parties prenantes Étape 8 : Finaliser l'architecture Étape 9 : Créer le document de définition de l'architecture

E. Opportunités et solutions • Associer les lacunes des éléments constitutifs aux lots de travaux qui combleront les lacunes.

© Le Groupe Ouvert

Figure 5-1 Phases/étapes clés de l'ADM au cours desquelles les éléments de base sont développés/spécifiés

## Blocs de construction

## Aperçu

L'Enterprise Continuum fournit des méthodes pour classer les artefacts (artifacts) d'architecture et de solution, à la fois internes et externes au référentiel d'architecture (architecture repository), à mesure qu'ils évoluent des architectures de base génériques aux architectures spécifiques à l'organisation.

Le continuum d'entreprise (enterprise continuum) permet à l'architecte d'articuler la perspective générale de quoi, pourquoi et comment l'architecture d'entreprise a été conçue avec les facteurs et les moteurs pris en compte. L'Enterprise Continuum constitue une aide importante à la communication et à la compréhension, tant au sein des entreprises individuelles qu'entre les entreprises clientes et les organisations de fournisseurs. Sans comprendre « où vous en êtes dans le continuum », les personnes qui discutent d’architecture peuvent souvent parler à contre-courant car elles font référence à différents points du continuum en même temps, sans s’en rendre compte.

Toute architecture est spécifique au contexte ; par exemple, il existe des architectures spécifiques à des clients individuels, des secteurs, des sous-systèmes, des produits et des services. Les architectes, tant du côté des acheteurs que des fournisseurs, doivent disposer d’un langage cohérent pour communiquer efficacement les différences entre les architectures. Un tel langage permettra l’efficacité de l’ingénierie et l’exploitation efficace des fonctionnalités des produits COTS. L'Enterprise Continuum fournit ce langage cohérent.

L'Enterprise Continuum permet d'organiser des artefacts (artifacts) d'architecture et des actifs de solutions réutilisables afin de maximiser les opportunités d'investissement dans l'architecture d'entreprise.

## Continuum d'entreprise et réutilisation de l'architecture

La façon la plus simple de concevoir l’Enterprise Continuum est de considérer le référentiel de tous les actifs de l’architecture. Il peut contenir des descriptions d'architecture, des modèles, des blocs de construction, des modèles, des points de vue d'architecture et d'autres artefacts (artifacts) - qui existent à la fois au sein de l'entreprise et dans l'industrie informatique en général, et que l'entreprise considère comme disponibles pour le développement d'architectures pour l'entreprise.

Des exemples d'architecture interne et d'artefacts (artifacts) de solution sont les livrables (deliverables) de travaux d'architecture antérieurs, qui sont disponibles pour être réutilisés. Des exemples d'architecture externe et d'artefacts (artifacts) de solutions sont la grande variété de modèles de référence industriels et de modèles d'architecture qui existent et qui émergent continuellement, y compris ceux qui sont hautement génériques (tels que le TOGAF TRM) ; ceux spécifiques à certains aspects de l'informatique (comme une architecture de services web, ou une architecture de gérabilité générique) ; ceux spécifiques à certains types de traitement de l'information, tels que le commerce électronique, la gestion de la chaîne d'approvisionnement, etc.; et ceux spécifiques à certaines industries verticales, comme les modèles générés par des consortiums verticaux comme le TM Forum (dans le secteur des Télécommunications), ARTS (Retail), Energistics® (Pétrotechnique), etc.

## Continuum d'entreprise et réutilisation de l'architecture
## Continuum d'entreprise

L'architecture d'entreprise détermine les artefacts (artifacts) d'architecture et de solution qu'une organisation inclut dans son référentiel d'architecture (architecture repository). La réutilisation est une considération majeure dans cette décision.

## Constituants du continuum d'entreprise

Un aperçu du contexte et des constituants du continuum d'entreprise (enterprise continuum) est présenté dans la figure 6-1.

## Facteurs externes
fournir un contexte

## Continuum d'entreprise
## Entreprise
## Dépôts
(y compris le référentiel d'exigences (requirements), le référentiel d'architecture (architecture repository), les magasins de conception et CMDB)

## Contexte et exigences de l'architecture

## Facteurs contextuels
architectures de forme

## Continuum architectural

## Le continuum de l'entreprise
fournit la structure et la classification des actifs dans les référentiels d'entreprise.

## Généralisation pour une réutilisation future

## Générique
## Architectures
## Spécifique
## Architectures

## Adaptation pour l'utilisation

## Guides et
prend en charge
## Guides et
prend en charge
## Guides et
prend en charge
## Guides et
prend en charge

## Dépôts d'entreprise
fournir des ressources à classer dans le continuum de l'entreprise.

## Généralisation pour une réutilisation future

## Générique
##Solutions
## Spécifique
##Solutions

## Adaptation pour l'utilisation

## Continuum de solutions

## Les solutions sont instanciées
au sein d'un déploiement
## Les solutions déployées deviennent
## Contexte architectural

## Solutions déployées

© Le Groupe Ouvert

## Figure 6-1 Continuum d'entreprise

Le continuum d'entreprise (enterprise continuum) est divisé en trois continuums distincts comme suit :

■Le continuum d'entreprise (voir Section 6.4) est le continuum le plus externe et classe les actifs liés au contexte de l'architecture d'entreprise globale.

Les classes d'actifs Enterprise Continuum peuvent influencer les architectures, mais ne sont pas directement utilisées lors du développement de l'architecture ADM. L'Enterprise Continuum classe les actifs contextuels utilisés pour développer des architectures, tels que les politiques, les normes, les initiatives stratégiques, les structures organisationnelles et les capacités au niveau de l'entreprise.
## Le
Enterprise Continuum peut également classer les solutions (par opposition aux descriptions ou spécifications des solutions). Enfin, l'Enterprise Continuum contient deux spécialisations, à savoir l'Architecture et le Solutions Continua.

■Le continuum d'architecture (voir Section 6.4.1) offre un moyen cohérent de définir et de comprendre les règles, représentations et relations génériques dans une architecture, y compris les relations de traçabilité et de dérivation (par exemple, pour montrer qu'une architecture spécifique à une organisation est basée sur une norme industrielle ou générique)

### Tableau 1 (page 96)

| Les facteurs externes fournissent le contexte. Référentiels de continuum d'entreprise (enterprise continuum) d'entreprise (y compris le référentiel d'exigences (requirements) de contexte et d'architecture, le référentiel d'architecture (architecture repository), les magasins de conception de facteurs contextuels, les architectures de forme et la CMDB). Les guides et les guides et les guides et les guides et les supports prennent en charge les supports prennent en charge la généralisation des référentiels d'entreprise pour une réutilisation future fournissent des ressources devant être classées génériquement spécifiques dans l'adaptation des solutions pour une utilisation dans le continuum d'entreprise (enterprise continuum) des solutions. continuum de solutions (solutions continuum) Les solutions sont instanciées Les solutions déployées s'inscrivent dans un contexte d'architecture de déploiement Solutions déployées © The Open Group |  | Les facteurs externes fournissent un contexte |
| --- | --- | --- |
| Référentiels d'entreprise (y compris le référentiel d'exigences (requirements), le référentiel d'architecture (architecture repository), les magasins de conception et CMDB) L'Enterprise Continuum fournit la structure et la classification des actifs dans les référentiels d'entreprise. Les référentiels d'entreprise fournissent des ressources à classer dans le continuum d'entreprise (enterprise continuum). © Le Groupe Ouvert | Contexte et exigences (requirements) de l'architecture de continuum d'entreprise (enterprise continuum) Les facteurs contextuels façonnent les architectures continuum d'architecture (architecture continuum) Généralisation pour une réutilisation future Architectures spécifiques génériques Adaptation pour une utilisation Architectures Guides et guides et guides et guides et supports supports supports supports Généralisation pour une réutilisation future Solutions spécifiques génériques Adaptation pour utilisation Solutions Solutions Continuum Les solutions sont instanciées Les solutions déployées deviennent dans un contexte de déploiement Architecture Solutions déployées |  |

### Tableau 2 (page 96)

| Guides et supports | Guides et supports | Guides et supports |
| --- | --- | --- |
|  |  |  |

## Continuum d'entreprise
## Constituants du continuum d'entreprise

Le continuum d'architecture (architecture continuum) représente une structuration de blocs de construction d'architecture (ABB) qui sont des actifs architecturaux réutilisables. Les ABB évoluent tout au long de leur cycle de vie de développement, depuis des entités abstraites et génériques jusqu'à des actifs d'architecture spécifique à l'organisation pleinement exprimés. Les actifs du continuum d'architecture (architecture continuum) seront utilisés pour guider et sélectionner les éléments du continuum de solutions (voir ci-dessous). Le continuum d'architecture (architecture continuum) montre les relations entre les cadres fondamentaux (tels que le cadre TOGAF), les architectures système communes (telles que l'III-RM), les architectures industrielles et les architectures d'entreprise. L'Architecture Continuum est un outil utile pour découvrir les points communs et éliminer les redondances inutiles.

■Le continuum de solutions (voir section 6.4.2) fournit une manière cohérente de décrire et de comprendre la mise en œuvre des actifs définis dans le continuum d'architecture (architecture continuum).

Le continuum de solutions (solutions continuum) définit ce qui est disponible dans l’environnement organisationnel en tant que SBB réutilisables. Les solutions sont le résultat d'accords entre clients et partenaires commerciaux qui mettent en œuvre les règles et les relations définies dans l'espace architectural. Le continuum de solutions (solutions continuum) aborde les points communs et les différences entre les produits, systèmes et services des systèmes mis en œuvre.

L'Enterprise Continuum classe les actifs d'architecture applicables à l'ensemble de la portée de l'architecture d'entreprise. Ces actifs, que l'on peut appeler des éléments constitutifs, peuvent représenter une variété d'éléments qui définissent et contraignent collectivement l'architecture d'entreprise. Ils peuvent prendre la forme de buts et d’objectifs commerciaux, d’initiatives stratégiques, de capacités, de politiques, de normes et de principes.

Le continuum d'entreprise (enterprise continuum) contient également le continuum d'architecture (architecture continuum) et le continuum de solutions (solutions continuum). Chacun de ces continuums est décrit plus en détail dans les sections suivantes.

## Continuum d'entreprise en détail

L'Enterprise Continuum est destiné à représenter la classification de tous les actifs disponibles pour une entreprise. Il classe les actifs qui existent au sein de l'entreprise ainsi que d'autres actifs dans l'environnement plus large qui sont pertinents pour l'entreprise, tels que les produits, la recherche, les facteurs de marché, les facteurs commerciaux, les stratégies commerciales et la législation.

La norme TOGAF est destinée à être un cadre pour la conduite de l'architecture d'entreprise et, par conséquent, de nombreux actifs qui résident dans le continuum d'entreprise (enterprise continuum) échappent à la prise en compte spécifique du cadre TOGAF. Cependant, les architectures sont fondamentalement façonnées par des préoccupations extérieures à la pratique de l’architecture et il est donc primordial que toute architecture reflète fidèlement le contexte externe.

Les facteurs contextuels spécifiques à identifier et à intégrer dans une architecture varient d’une architecture à l’autre. Cependant, les facteurs contextuels typiques pour le développement d’une architecture sont susceptibles d’inclure :

■Facteurs d'influence externes, tels que les changements réglementaires, les avancées technologiques et l'activité des concurrents

■Stratégie et contexte de l'entreprise, y compris les fusions, acquisitions et autres exigences (requirements) de transformation de l'entreprise

■Opérations commerciales actuelles, reflétant les architectures et solutions déployées

En observant le contexte de l'architecture, on peut constater que l'activité de développement d'architecture s'inscrit dans un cycle de vie d'entreprise plus large en changement continu.

## Continuum d'entreprise en détail
## Continuum d'entreprise

Les ABB sont définis par rapport à un ensemble de facteurs contextuels, puis réalisés via les SBB. Les CFF sont déployés en tant que solutions réelles et deviennent partie intégrante du modèle opérationnel de base de l'entreprise. Le modèle opérationnel de l’entreprise et les informations empiriques sur les performances de l’entreprise façonnent le contexte et les exigences (requirements) du changement futur. Enfin, ces nouvelles exigences (requirements) de changement créent une boucle de rétroaction pour influencer la création de nouvelles architectures cibles.

## Continuum architectural

Le continuum d'architecture (architecture continuum) illustre comment les architectures sont développées et évoluées à travers un continuum allant des architectures de base, telles que le guide de la série TOGAF® : le modèle de référence technique (TRM) TOGAF® en passant par les architectures de systèmes communes et les architectures industrielles, et jusqu'aux propres architectures spécifiques à l'organisation d'une entreprise.

Les flèches du continuum d'architecture (architecture continuum) représentent la relation qui existe entre les différentes architectures du continuum d'architecture (architecture continuum). La direction vers la gauche se concentre sur la satisfaction des besoins et des exigences (requirements) commerciales de l'entreprise, tandis que la direction vers la droite se concentre sur l'exploitation des composants architecturaux et des éléments de base.

© Le Groupe Ouvert

## Figure 6-2 Continuum d'architecture

Les besoins et les exigences (requirements) de l'entreprise sont abordés de plus en plus en détail de gauche à droite. L’architecte cherchera généralement à trouver des éléments architecturaux réutilisables vers la gauche du continuum. Lorsqu'aucun élément n'est trouvé, les exigences (requirements) relatives aux éléments manquants sont transmises à gauche du continuum pour incorporation. Ceux qui mettent en œuvre des architectures au sein de leur propre organisation peuvent utiliser les mêmes modèles de continuum spécialisés pour leur entreprise.

Les quatre types d'architecture particuliers illustrés dans la figure 6-2 sont destinés à indiquer la gamme de différents types d'architecture qui peuvent être développés à différents points du continuum ; ce ne sont pas des étapes fixes dans un processus.

De nombreux types d'architecture différents peuvent apparaître à des points intermédiaires entre ceux illustrés dans la figure 6-2. Bien que le continuum de transformation évolutive illustré ne représente pas un processus formel, il représente néanmoins une progression qui se produit à plusieurs niveaux :

■Logique à physique

![Image extraite page 98](../togaf_standard_architecture_content/images/image-007.png)

![Image extraite page 98](../togaf_standard_architecture_content/images/image-008.png)

## Continuum d'entreprise
## Continuum d'entreprise en détail

■Hor izontal (axé sur l'informatique) à vertical (axé sur l'entreprise)

■Généralisation à spécialisation

■Taxonomie pour une spécification d'architecture complète et spécifique

À chaque point du continuum, une architecture est conçue en termes de concepts de conception et d’éléments de base disponibles et pertinents à ce point.

Les quatre architectures illustrées dans la figure 6-2 représentent les principales classifications d'architectures potentielles et seront pertinentes et familières à de nombreux architectes. Ils sont analysés en détail ci-dessous.

## Architecture des fondations

Une architecture de fondation se compose de composants génériques, d'interrelations, de principes et de lignes directrices qui fournissent une base sur laquelle des architectures plus spécifiques peuvent être construites. L'ordre de créer des modèles spécifiques à l'organisation.

Le TOGAF TRM est un exemple d’architecture de fondation. Il s’agit d’une architecture fondamentale sur laquelle peuvent s’appuyer d’autres architectures plus spécifiques. Consultez le guide de la série TOGAF® : Le modèle de référence technique (TRM) TOGAF® pour plus de détails.

## Architectures de systèmes communes

Les architectures de systèmes communes guident la sélection et l'intégration de services spécifiques de l'architecture de base afin de créer une architecture utile pour créer des solutions communes (c'est-à-dire hautement réutilisables) dans un grand nombre de domaines pertinents.

Des exemples d'architectures de systèmes communes comprennent : une architecture de sécurité, une architecture de gestion, une architecture de réseau, une architecture d'opérations, etc. Chacune est incomplète en termes de fonctionnalité globale du système, mais est complète en termes d'un domaine de problème particulier (sécurité, gérabilité, mise en réseau, opérations, etc.), de sorte que les solutions mettant en œuvre l'architecture constituent des éléments de base réutilisables pour la création d'états de fonctionnement fonctionnellement complets de l'entreprise.

Les autres caractéristiques des architectures de systèmes communes comprennent :

■ Reflète les exigences (requirements) spécifiques à un domaine de problème générique

■Définit les éléments de base spécifiques à un domaine de problème générique

■Définit les normes commerciales, de données, d'applications ou technologiques pour la mise en œuvre de ces éléments de base

■ Fournit des éléments de base pour une réutilisation facile et des coûts réduits

Le modèle de référence de l'infrastructure d'information intégrée TOGAF (III-RM) - voir le TOGAF®

Guide de la série : Le modèle de référence d'infrastructure d'information intégrée TOGAF (III-RM) - est un modèle de référence qui prend en charge la description de l'architecture de systèmes commune dans le domaine d'application qui se concentre sur les exigences (requirements), les éléments de base et les normes relatifs à la vision du flux d'informations sans frontières.

## Continuum d'entreprise en détail
## Continuum d'entreprise

## Architectures industrielles

Les architectures industrielles guident l'intégration de composants de systèmes communs avec des composants spécifiques à un secteur et guident la création de solutions industrielles pour des problèmes clients ciblés au sein d'un secteur particulier.

Un exemple typique de composant spécifique à un secteur est un modèle de données représentant les capacités et les processus commerciaux spécifiques à un secteur vertical particulier, tel que l'architecture « magasin actif » du secteur de la vente au détail, ou une architecture industrielle qui intègre le modèle de données Energistics (voir www.energistics.org).

Les autres caractéristiques des architectures industrielles comprennent :

■Reflète les exigences (requirements) et les normes spécifiques à une industrie verticale

■Définit les éléments de base spécifiques à un domaine de problème générique

■Contient des données logiques et des modèles de processus spécifiques à l'industrie

■Contient des applications et des modèles de processus spécifiques au secteur, ainsi que des règles métier spécifiques au secteur.

■ Fournit des lignes directrices pour tester des collections de systèmes

■Encourage les niveaux d'interopérabilité dans l'ensemble de l'industrie

## Architectures spécifiques à l'organisation

Les architectures spécifiques à l'organisation décrivent et guident le déploiement final des composants de solution pour une entreprise particulière ou un réseau étendu d'entreprises connectées.

Il peut y avoir une variété d'architectures spécifiques à l'organisation qui sont nécessaires pour répondre efficacement aux exigences (requirements) de l'organisation en définissant les architectures avec des niveaux de détail croissants. Alternativement, cela pourrait aboutir à plusieurs architectures spécifiques à l'organisation plus détaillées pour des entités spécifiques au sein de l'entreprise mondiale. La décomposition des architectures spécifiques à l'organisation en éléments constitutifs est abordée dans la norme TOGAF - Application de l'ADM.

L'architecture spécifique à l'organisation guide la personnalisation finale de la solution et présente les caractéristiques suivantes :

■Fournit un moyen de communiquer et de gérer les opérations commerciales dans les quatre domaines d'architecture

■ Reflète les exigences (requirements) spécifiques à une entreprise particulière

■Définit les éléments de base spécifiques à une entreprise particulière

■Contient des modèles commerciaux, des données, des applications et des technologies spécifiques à l'organisation

■Fournit un moyen d'encourager la mise en œuvre de solutions appropriées pour répondre aux besoins de l'entreprise

■ Fournit les critères permettant de mesurer et de sélectionner les produits, solutions et services appropriés.

■Fournit une voie évolutive pour soutenir la croissance et les nouveaux besoins commerciaux

### Liens (page 100)

- [http://www.energistics.org](http://www.energistics.org)

## Continuum d'entreprise
## Continuum d'entreprise en détail

## Continuum de solutions

Le continuum de solutions (solutions continuum) représente la spécification détaillée et la construction des architectures aux niveaux correspondants du continuum d'architecture (architecture continuum). À chaque niveau, le continuum de solutions (solutions continuum) est une population de l'architecture avec des éléments de base de référence - soit des produits achetés, soit des composants construits - qui représentent une solution aux besoins commerciaux de l'entreprise exprimés à ce niveau. Un référentiel alimenté basé sur le continuum de solutions (solutions continuum) peut être considéré comme un inventaire de solutions ou une bibliothèque de réutilisation, ce qui peut ajouter une valeur significative à la tâche de gestion et de mise en œuvre des améliorations de l'entreprise.

Le continuum de solutions (solutions continuum) est illustré à la figure 6-3.

© Le Groupe Ouvert

## Fondation
##Solutions
## Systèmes communs
##Solutions
## Industrie
##Solutions
## Spécifique à l'organisation
##Solutions

## Figure 6-3 Continuum de solutions

« Se déplacer vers la droite » dans le continuum de solutions (solutions continuum) vise à fournir de la valeur aux solutions (c'est-à-dire que les solutions de base apportent de la valeur dans la création de solutions de systèmes communs ; les solutions de systèmes communs sont utilisées pour créer des solutions industrielles ; et les solutions industrielles sont utilisées pour créer des solutions spécifiques à l'organisation). « Vers la gauche » dans le continuum de solutions (solutions continuum) vise à répondre aux besoins des entreprises. Ces deux points de vue sont importants pour une entreprise qui tente de se concentrer sur ses besoins tout en maximisant l'utilisation des ressources disponibles grâce à l'effet de levier.

Les sous-sections suivantes décrivent chacun des types de solutions du continuum de solutions (solutions continuum).

## Solutions de fondation

Les solutions de base sont des concepts, des outils, des produits, des services et des composants de solution hautement génériques qui constituent les fournisseurs fondamentaux de capacités. Les services comprennent des services professionnels - tels que des services de formation et de conseil - qui garantissent une valeur d'investissement maximale des solutions dans les plus brefs délais ; et des services de support - tels que Help Desk - qui garantissent la valeur maximale possible des solutions (services qui garantissent des mises à jour et des mises à niveau en temps opportun des produits et des systèmes).

Des exemples de solutions de base incluraient des langages de programmation, des systèmes d'exploitation, des structures de données fondamentales (telles que EDIFACT), des approches génériques de structuration de l'organisation, des structures de base pour l'organisation des opérations informatiques (telles que ITIL® ou l'architecture de référence IT4IT), etc.

![Image extraite page 101](../togaf_standard_architecture_content/images/image-009.png)

## Continuum d'entreprise en détail
## Continuum d'entreprise

## Solutions de systèmes communs

Une solution de systèmes communs est une mise en œuvre d'une architecture de systèmes communs composée d'un ensemble de produits et de services, qui peuvent être certifiés ou marqués. Il représente le plus grand dénominateur commun pour une ou plusieurs solutions dans les segments industriels pris en charge par la solution Common Systems.

Les solutions de systèmes communs représentent des ensembles d'exigences (requirements) et de capacités communes, plutôt que celles spécifiques à un client ou à un secteur particulier. Les solutions de systèmes communs fournissent aux organisations des environnements d'exploitation spécifiques aux besoins opérationnels et informationnels, tels qu'un traitement des transactions à haute disponibilité et des systèmes d'entreposage de données évolutifs. Des exemples de solutions de systèmes communs incluent un produit de système de gestion d'entreprise ou un produit de système de sécurité.

Les fournisseurs de systèmes informatiques sont les fournisseurs typiques de solutions de systèmes communs centrées sur la technologie. Les fournisseurs de « logiciels en tant que service » sont des fournisseurs typiques de solutions d'applications courantes. Les fournisseurs d'externalisation des processus métiers sont des fournisseurs typiques de solutions de systèmes communs centrées sur les capacités métiers.

## Solutions industrielles

Une solution industrielle est une implémentation d'une architecture industrielle, qui fournit des packages réutilisables de composants et de services communs spécifiques à un secteur.

Les composants fondamentaux sont fournis par Common Systems Solutions et/ou Foundation Solutions, et sont complétés par des composants spécifiques au secteur. Les exemples incluent : un schéma de base de données physique ou un périphérique de point de service spécifique à un secteur.

Les solutions industrielles sont des achats globaux spécifiques à un secteur, prêts à être adaptés aux besoins d'une organisation individuelle.

Dans certains cas, une solution industrielle peut inclure non seulement une mise en œuvre de l'architecture industrielle, mais également d'autres éléments de solution, tels que des produits, des services et des solutions système spécifiques, appropriés à cette industrie.

## Solutions spécifiques à l'organisation

Une solution spécifique à une organisation est une implémentation de l'architecture spécifique à une organisation qui fournit les capacités métier requises. Étant donné que les solutions sont conçues pour des opérations commerciales spécifiques, elles contiennent la plus grande quantité de contenu unique afin de s'adapter aux différentes personnes et processus d'organisations spécifiques.

Construire des solutions spécifiques à l'organisation sur des solutions industrielles, des solutions de systèmes communs et des solutions de base est le principal objectif de connecter le continuum d'architecture (architecture continuum) au continuum de solutions (solutions continuum), tel que guidé par les architectes d'une entreprise.

Une solution spécifique à l'organisation sera structurée afin de prendre en charge des SLA spécifiques afin d'assurer la prise en charge des systèmes opérationnels aux niveaux de service souhaités. Par exemple, un fournisseur d'hébergement d'applications tiers peut proposer différents niveaux de support pour les systèmes opérationnels. Ces accords définiraient les termes et conditions de ce soutien.

D'autres facteurs clés à définir dans une solution spécifique à l'organisation sont les paramètres opérationnels clés et les mesures de qualité qui peuvent être utilisés pour surveiller et gérer l'environnement.

L'Enterprise Continuum peut fournir un lien clé entre le personnel d'architecture, de développement et d'exploitation en leur permettant de communiquer et de parvenir à un accord sur les besoins de support opérationnel anticipés. Le personnel des opérations peut à son tour accéder à l'Enterprise

## Continuum d'entreprise
## Continuum d'entreprise en détail

Continuum pour obtenir des informations concernant les concepts opérationnels et les exigences (requirements) de support de service du système déployé.

## Le continuum d'entreprise et l'ADM

Le TOGAF ADM décrit le processus de développement d'une architecture spécifique à l'entreprise et d'une ou plusieurs solutions spécifiques à l'entreprise qui sont conformes à cette architecture en adoptant et en adaptant (le cas échéant) des architectures et des solutions génériques (de gauche à droite dans la classification du continuum). De la même manière, les architectures et solutions spécifiques qui s'avèrent crédibles et efficaces seront généralisées pour être réutilisées (de droite à gauche dans la classification du continuum).

Aux endroits pertinents du TOGAF ADM, il y a des pointeurs vers des actifs d'architecture utiles au niveau de généralité pertinent dans la classification du continuum. Ces actifs peuvent inclure des modèles de référence de The Open Group et des industries en général.

La bibliothèque TOGAF fournit des modèles de référence à prendre en compte pour une utilisation dans le développement de l'architecture d'une organisation.

Cependant, lors du développement d'architectures dans les différents domaines d'une architecture d'entreprise globale, l'architecte devra envisager l'utilisation et la réutilisation d'une grande variété d'actifs d'architecture différents, et l'Enterprise Continuum fournit une approche pour catégoriser et communiquer ces différents actifs.

## Le continuum de l'entreprise et votre organisation

Les sections précédentes ont décrit le continuum d'entreprise (enterprise continuum), le continuum d'architecture (architecture continuum) et le continuum de solutions (solutions continuum). Les sections suivantes décrivent les relations entre chacun des trois continuums et la manière dont ces relations doivent être appliquées au sein de votre organisation.

## Relations

Chacun des trois continuums contient des informations sur l’évolution des architectures au cours de leur cycle de vie :

■L'Enterprise Continuum fournit un contexte global pour les architectures et les solutions, et classe les actifs qui s'appliquent à l'ensemble du périmètre de l'entreprise.

■Le continuum d'architecture (architecture continuum) fournit un mécanisme de classification des actifs qui définissent collectivement l'architecture à différents niveaux d'évolution, du générique au spécifique.

■Le continuum de solutions (solutions continuum) fournit la classification des actifs pour décrire les solutions spécifiques à l'organisation qui peuvent être mises en œuvre pour atteindre l'intention de l'architecture.

Les relations entre le continuum d'architecture (architecture continuum) et le continuum de solutions (solutions continuum) sont illustrées à la figure 6-4.

## Le continuum de l'entreprise et votre organisation
## Continuum d'entreprise

## Commun
## Systèmes
## Architectures
## Industrie
## Architectures
## Spécifique à l'organisation
## Architectures
## Fondation
## Architectures

## Systèmes communs
##Solutions
## Industrie
##Solutions
## Spécifique à l'organisation
##Solutions
## Fondation
##Solutions

© Le Groupe Ouvert

## Figure 6-4 Relations entre l'architecture et les solutions Continua

La relation entre le continuum d'architecture (architecture continuum) et le continuum de solutions (solutions continuum) est une relation d'orientation, d'orientation et de soutien. Par exemple, les architectures de fondation guident la création ou la sélection de solutions de fondation. Foundation Solutions soutient l'architecture de base en aidant à réaliser l'architecture définie dans le continuum d'architecture (architecture continuum). L'architecture de fondation guide également le développement de solutions de fondation, en fournissant une orientation architecturale, des exigences (requirements) et des principes qui guident la sélection et la réalisation de solutions appropriées. Une relation similaire existe entre les autres éléments du continuum d'entreprise (enterprise continuum).

L'Enterprise Continuum présente des mécanismes pour aider à améliorer la productivité grâce à l'effet de levier. L'Architecture Continuum offre une manière cohérente de comprendre les différentes architectures et leurs composants. Le continuum de solutions (solutions continuum) offre une manière cohérente de comprendre les différents produits, systèmes, services et solutions requis.

## L'entreprise
Le continuum ne doit pas être interprété comme représentant des relations strictement enchaînées. Les architectures spécifiques à l'organisation peuvent contenir des composants d'une architecture de systèmes commune, et les solutions spécifiques à l'organisation peuvent contenir des solutions de base. Les relations décrites dans la Figure 6-1 sont une illustration montrant les opportunités d'exploitation des composants d'architecture et de solution.

![Image extraite page 104](../togaf_standard_architecture_content/images/image-010.png)

![Image extraite page 104](../togaf_standard_architecture_content/images/image-011.jpeg)

## Continuum d'entreprise
## Le continuum de l'entreprise et votre organisation

## Votre entreprise

La norme TOGAF vous fournit une méthode pour « architecturer » les systèmes de votre entreprise. Votre organisation d'architecture devra gérer chaque type d'architecture décrit ci-dessus. Par exemple, il est recommandé de disposer de votre propre architecture de base qui régit tous vos systèmes. Vous devez également disposer de vos propres architectures de systèmes communes qui régissent les principaux systèmes partagés, tels que le système de réseau ou le système de gestion. Vous pouvez disposer de vos propres architectures spécifiques à votre secteur qui régissent la manière dont vos systèmes doivent se comporter au sein de votre secteur. Enfin, tout service ou organisation donné au sein de votre entreprise peut avoir besoin de sa propre architecture spécifique à l'organisation pour régir les systèmes de ce service.

Votre organisation d'architecture adoptera ou adaptera les architectures existantes, ou développera ses propres architectures à partir de zéro. Dans les deux cas, la norme TOGAF est un outil pour vous aider. Il fournit une méthode pour vous aider à générer/maintenir tout type d'architecture au sein du continuum d'architecture (architecture continuum) tout en tirant parti des actifs d'architecture déjà définis, internes ou externes à votre organisation. Le TOGAF ADM vous aide à réutiliser les actifs de l'architecture, rendant votre organisation architecturale plus efficace et efficiente.

## Continuum d'entreprise

## Aperçu

L’exploitation d’une capacité d’architecture mature au sein d’une grande entreprise crée un énorme volume de production architecturale. La gestion et l'exploitation efficaces de ces produits de travaux architecturaux nécessitent une taxonomie formelle pour différents types d'actifs architecturaux ainsi que des processus et des outils dédiés au stockage de contenu architectural.

Cette section fournit un cadre structurel pour un référentiel d'architecture (architecture repository) qui permet à une entreprise de distinguer les différents types d'actifs architecturaux qui existent à différents niveaux d'abstraction dans l'organisation. Ce référentiel d'architecture (architecture repository) fait partie du référentiel d'entreprise plus large, qui offre la possibilité de lier les actifs architecturaux aux composants des référentiels de conception détaillée, de déploiement et de gestion des services.

À un niveau élevé, les classes d’informations architecturales suivantes devraient être conservées dans un référentiel d’architecture :

■Le métamodèle (metamodel) d'architecture décrit l'application organisationnellement adaptée d'un cadre d'architecture, y compris une méthode de développement d'architecture et un métamodèle (metamodel) pour le contenu de l'architecture.

■La capacité d'architecture définit les paramètres, les structures et les processus qui soutiennent la gouvernance (governance) du référentiel d'architecture (architecture repository).

■Le paysage architectural présente une représentation architecturale des actifs utilisés ou prévus par l'entreprise à des moments particuliers.

■La bibliothèque de normes capture les normes auxquelles les nouvelles architectures doivent se conformer, qui peuvent inclure des normes industrielles, des produits et services sélectionnés auprès de fournisseurs ou des services partagés déjà déployés au sein de l'organisation.

■La bibliothèque de référence fournit des lignes directrices, des modèles, des modèles et d'autres types de documents de référence qui peuvent être exploités afin d'accélérer la création de nouvelles architectures pour l'entreprise.

■Le référentiel de gouvernance (governance) fournit un enregistrement des activités de gouvernance (governance) dans l'ensemble de l'entreprise.

■Le
## Référentiel des exigences d'architecture
fournit une vue de toutes les exigences (requirements) d'architecture autorisées qui ont été convenues avec le conseil d'architecture (architecture board)

■Le
## Paysage des solutions
présente une représentation architecturale des CFF soutenant le paysage architectural qui ont été planifiés ou déployés par l'entreprise

Les relations entre ces zones du référentiel d'architecture (architecture repository) sont illustrées dans la Figure 7-1.

## Aperçu
## Référentiel d'architecture Arc

© Le Groupe Ouvert

## Référentiel d'entreprise

## Métamodèle d'architecture

## Dépôt d'architecture

## Méthode architecturale
## Métamodèle d'entreprise

## Artefacts dans le
les paysages sont structurés selon le cadre
## Bonne pratique
crée une architecture de référence

## Référence
## Bibliothèque

## Référence
modèles adoptés par l’entreprise

##Architecture
## Paysage

##Solutions
## Paysage

## Externe
## Référence
## Modèles

## Organisation
## Référence
## Matériaux

## Adopté
par l'entreprise

## Stratégique
## Architectures

##Solution
## Bâtiment
## Blocs

## Active le
entreprise

## segment
## Architectures

## Les normes ont
implémentations de référence

## Normes
sont respectées

## Capacité
## Architectures

## Normes
## Bibliothèque

## Normes
adopté par l'entreprise

## Normes commerciales

## Externe
## Normes

## Meilleur
la pratique crée des normes

## Affaires
résultats obtenus

## Normes de données

## Normes d'application

## Normes technologiques

## Le paysage
est régi
## La conformité est régie

##Architecture
## Exigences
## Référentiel

## Pilotes
pour l'entreprise

## Référentiel de gouvernance

## Stratégique
## Exigences

## Visibilité et
escalade

## Capacité
## Évaluations
## Journal de décision

## Conformité
## Évaluations

## Projet
## Portefeuille

## Performances
## Mesure

## segment
## Exigences

## Calendrier

##Architecture
## Tableau

##Architecture
## Conseil d'administration
et gère la capacité

## Capacité architecturale

## Capacité
## Exigences

## Compétences
## Référentiel

##Architecture
## Charte

## Organisation
##Structure

## Figure 7-1 Vue générale du référentiel d'architecture

Les sections suivantes décrivent la structure et le contenu des zones de stockage.

## Paysage architectural

Le paysage architectural présente des vues architecturales de l’état de l’entreprise à des moments particuliers. En raison du volume considérable et des divers besoins des parties prenantes dans l’ensemble d’une entreprise, le paysage architectural est divisé en trois niveaux de granularité :

1. Les architectures stratégiques (voir la norme TOGAF - Méthode de développement d'architecture) montrent une vue récapitulative à long terme de l'ensemble de l'entreprise. Les architectures stratégiques fournissent un cadre d'organisation pour les activités opérationnelles et de changement et permettent de définir des orientations au niveau exécutif.

2. Les architectures de segments (voir la norme TOGAF - Méthode de développement d'architecture) fournissent des modèles opérationnels plus détaillés pour les domaines d'une entreprise. Les architectures de segments peuvent être utilisées au niveau du programme ou du portefeuille pour organiser et aligner opérationnellement des activités de changement plus détaillées.

### Tableau 1 (page 108)

| © The Open Group Enterprise Repository Architecture Architecture du référentiel métamodèle (metamodel) Architecture Méthode métamodèle (metamodel) d'entreprise (enterprise metamodel) Les artefacts (artifacts) dans le paysage de référence sont structurés selon les meilleures pratiques La bibliothèque au cadre crée une référence Solutions Architecture Architecture Paysage Organisation Référence Stratégique Abdyopthte ed Architectures de matériaux Solution d'entreprise Permet à l'entreprise de construire des blocs de segments Les architectures Les normes ont des normes de référence sont des implémentations respectées Capacité avec les normes Bibliothèque d'architectures Normes commerciales Business Meilleures pratiques de résultats Normes de données fournies stc arne da ate rds s Architecture des normes d'application Le paysage Normes technologiques Les exigences (requirements) sont régies Référentiel La conformité est régie Pilotes gouvernance (governance) Référentiel Stratégique pour l'entreprise des exigences (requirements) Journal de décision Conformité Évaluations des capacités Évaluations Calendrier des segments exigences (requirements) de performance du projet Portefeuille Architecture de mesure Capacité Compétences en capacités Architecture d'organisation exigences (requirements) Référentiel Structure Charte | Modèles de référence adoptés par l'entreprise Modèles de référence externes Normes adoptées par l'entreprise Normes externes Visibilité et escalade Architecture conseil d'architecture (architecture board) Le Conseil oriente et gère la capacité |
| --- | --- |

### Tableau 2 (page 108)

| référentiel d'architecture (architecture repository) Architecture métamodèle (metamodel) Méthode d'architecture métamodèle (metamodel) d'entreprise (enterprise metamodel) Les artefacts (artifacts) dans le paysage de référence sont structurés selon les meilleures pratiques La bibliothèque au cadre crée une référence Solutions Architecture Architecture Paysage Organisation Référence Stratégique Abdyopt thte ed Architectures de matériaux Solution d'entreprise Permet à l'entreprise de construire des blocs de segments Les architectures Les normes ont des normes de référence sont des implémentations respectées Capacité avec les normes Architectures Bibliothèque Normes d'entreprise Meilleures pratiques de résultats Normes de données fournies Normes de données fournies Architecture des normes d'application paysage Technologie Normes Les exigences (requirements) sont régies Référentiel La conformité est régie Pilotes gouvernance (governance) Référentiel Stratégique pour l'entreprise des exigences (requirements) Journal de décision Conformité Évaluations des capacités Évaluations Calendrier des segments exigences (requirements) de performance du projet Portefeuille Architecture de mesure Capacité Compétences en capacité Architecture d'organisation exigences (requirements) Référentiel Structure Charte |  |  |
| --- | --- | --- |
|  | Architecture Capacité Compétences Organisation Architecture Référentiel Structure Charte |  |
|  |  |  |

## Dépôt d'architecture
## Paysage architectural

3. Les architectures de capacités (voir la norme TOGAF - Méthode de développement d'architecture) montrent de manière plus détaillée comment l'entreprise peut prendre en charge une unité de capacité particulière. Les architectures de capacités sont utilisées pour fournir un aperçu des capacités actuelles, des capacités cibles et des incréments de capacités et permettent de regrouper des lots de travaux et des projets individuels au sein de portefeuilles et de programmes gérés.

## Bibliothèque de référence

## Aperçu

La bibliothèque de référence fournit un référentiel contenant des documents de référence qui doivent être utilisés pour développer des architectures. Les documents de référence détenus peuvent être obtenus à partir de diverses sources, notamment :

■Organismes de normalisation

■Vendeurs de produits et services

■Communautés ou forums industriels

■Modèles standards

■Bonnes pratiques d'entreprise

La bibliothèque de référence doit contenir :

■Architectures de référence

■Modèles de référence

■Bibliothèque de points de vue

■Modèles

Remarque : Les termes architecture de référence et modèle de référence ne sont pas utilisés avec précaution dans la plupart des publications. L'architecture de référence et le modèle de référence ont la même relation que l'architecture et le modèle. L’un ou l’autre peut exister en tant qu’état générique ou spécifique à une organisation. En règle générale, une architecture de référence générique fournit à l'équipe d'architecture un aperçu de son architecture de référence spécifique à une organisation qui sera personnalisée pour une organisation spécifique. Par exemple, une architecture de référence générique peut identifier un besoin de modèles de données. Un exemple d’architecture de référence est l’architecture de référence IT4IT, qui définit également un modèle d’information commun pour la gestion informatique. Un autre exemple est le TM Forum eTOM et le SID en tant qu'architecture de référence spécifique à une organisation.

Afin de séparer les différentes classes de matériaux de référence architecturaux, la Bibliothèque de référence peut utiliser le continuum d'architecture (architecture continuum) comme méthode de classification.

## Bibliothèque de référence
## Dépôt d'architecture

© Le Groupe Ouvert

## Figure 7-2 Continuum d'architecture

Le continuum d'architecture (architecture continuum), comme le montre la figure 7-2, peut être considéré comme un système de classification de bibliothèque de référence. En tant que tel, il illustre comment les architectures de référence peuvent être organisées à travers une gamme allant des architectures de base aux architectures spécifiques à l'industrie, en passant par une architecture spécifique à l'organisation.

Les besoins et les exigences (requirements) de l'entreprise sont abordés dans une abstraction décroissante de gauche à droite. L'architecte trouvera généralement davantage d'éléments architecturaux réutilisables vers la gauche de la plage. Lorsqu'aucun élément n'est trouvé, les exigences (requirements) relatives aux éléments manquants sont transmises à gauche de la plage pour incorporation.

A travers cet exercice il est important de garder à l’esprit les notions de niveaux et de cloisons. À différents niveaux de granularité, il peut exister des matériaux de référence appropriés au niveau, et les partitions au sein du paysage architectural peuvent utiliser différents matériaux de référence (voir la norme TOGAF - Application de l'ADM).

## Bibliothèque de normes

## Aperçu

La bibliothèque de normes fournit une zone de stockage contenant un ensemble de spécifications auxquelles les architectures doivent se conformer. L'établissement d'une bibliothèque de normes fournit une base sans ambiguïté pour la gouvernance (governance) de l'architecture car :

■Les normes sont facilement accessibles aux projets et les obligations du projet peuvent donc être comprises et planifiées.

■Les normes sont énoncées de manière claire et sans ambiguïté, afin que leur conformité puisse être évaluée objectivement

![Image extraite page 110](../togaf_standard_architecture_content/images/image-007.png)

![Image extraite page 110](../togaf_standard_architecture_content/images/image-008.png)

## Dépôt d'architecture
## Bibliothèque de normes

## Types de normes

Les normes se répartissent généralement en trois classes :

■Obligations légales et réglementaires : ces normes sont imposées par la loi et une entreprise doit donc s'y conformer ou faire face à de graves conséquences.

■Normes industrielles : ces normes sont établies par des organismes industriels, tels que The Open Group, et sont ensuite sélectionnées par l'entreprise pour adoption.

Les normes industrielles offrent un potentiel d’interopération et de partage entre les entreprises, mais échappent également au contrôle de l’entreprise et doivent donc être activement surveillées.

■Normes organisationnelles : ces normes sont définies au sein de l'organisation et sont basées sur les aspirations de l'entreprise (par exemple, sélection d'applications standards pour prendre en charge la consolidation du portefeuille)

Les normes organisationnelles exigent des processus permettant les exemptions et l’évolution des normes.

## Cycle de vie des normes

Les normes n’existent généralement pas pour toujours. Les nouvelles normes sont identifiées et gérées via un processus de cycle de vie.

Généralement, les normes passent par les étapes suivantes :

■Norme proposée : une norme potentielle a été identifiée pour l'organisation, mais n'a pas encore été évaluée pour son adoption.

■Norme provisoire (également connue sous le nom de norme d'essai) : une norme provisoire a été identifiée comme une norme potentielle pour l'organisation, mais n'a pas été essayée et testée à un niveau où sa valeur est pleinement comprise

Les projets souhaitant adopter des normes provisoires peuvent le faire, mais dans des conditions pilotes spécifiques, afin que la viabilité de la norme puisse être examinée plus en détail.

■Standard (également connu sous le nom de norme active) : une norme définit une solution grand public qui doit généralement être utilisée comme approche de choix.

■Norme de suppression progressive (également connue sous le nom de norme obsolète) : une norme de suppression progressive approche la fin de son cycle de vie utile.

Les projets qui réutilisent des composants existants peuvent généralement continuer à utiliser les normes de suppression progressive. Le déploiement de nouvelles instances de la norme de suppression progressive est généralement découragé.

■Norme retirée (également connue sous le nom de norme obsolète) : une norme retirée n'est plus acceptée comme valide dans le paysage.

Dans la plupart des cas, des mesures correctives devraient être prises pour retirer la norme retirée du paysage. Les activités de modification sur une norme retirée ne doivent être acceptées que dans le cadre d'un plan global de déclassement.

Toutes les normes doivent être révisées périodiquement pour garantir qu’elles se situent à la bonne étape de leur cycle de vie. Dans le cadre de la gestion du cycle de vie des normes, l'impact d'un changement de statut du cycle de vie doit être pris en compte afin de comprendre l'impact paysager d'un changement de norme et de planifier des actions appropriées pour y répondre.

## Bibliothèque de normes
## Dépôt d'architecture

## Classification des normes dans la bibliothèque de normes

Les normes de la bibliothèque de normes sont classées en fonction des éléments constitutifs du métamodèle (metamodel) d'entreprise (enterprise metamodel) TOGAF. Chaque entité de métamodèle (metamodel) peut potentiellement être associée à des normes (par exemple, service métier, composant technologique).

Les normes peuvent concerner des éléments de base « approuvés » (par exemple, une liste de composants technologiques standards) ou peuvent spécifier l'utilisation appropriée d'un élément de base (par exemple, des scénarios dans lesquels l'infrastructure de messagerie est appropriée, des normes de communication d'application sont définies).

Au niveau supérieur, les normes sont classées selon les domaines de l'architecture TOGAF, comprenant les domaines suivants :

■Normes commerciales :

- Capacités commerciales partagées standard

- Définitions standard des rôles et des acteurs

- Normes de sécurité et de gouvernance (governance) de l'activité des entreprises

■Normes de données :

- Codage standard et valeurs pour les données

- Structures standards et pour tapis pour données

- Normes d'origine et de propriété des données

- Restrictions sur la réplication et l'accès

■Normes d'application :

- Applications standards/partagées prenant en charge des fonctions métier spécifiques

- Normes de communication et d'interopérabilité des applications

- Normes d'accès, de présentation et de style

■Normes technologiques ;

- Produits matériels standards

- Produits logiciels standards

- Normes pour le développement de logiciels

## Dépôt d'architecture
## Bibliothèque de normes

## Référentiel de gouvernance

## Aperçu

Le référentiel de gouvernance (governance) fournit une zone de référentiel pour conserver les informations partagées relatives à la gouvernance (governance) continue des projets. Il est important de maintenir un référentiel partagé d’informations sur la gouvernance (governance), car :

■ Il est important de conserver et d'accéder en permanence aux décisions prises au cours des projets (telles que les écarts aux normes ou la justification d'une approche architecturale particulière).

Par exemple, si un système doit être remplacé, il est très utile de connaître les décisions architecturales clés qui ont façonné la mise en œuvre initiale, car cela mettra en évidence des contraintes qui autrement pourraient être obscurcies.

■De nombreuses parties prenantes sont intéressées par le résultat de la gouvernance (governance) du projet (par exemple, d'autres projets, les clients du projet, le comité d'architecture, etc.)

## Contenu du référentiel de gouvernance

Le référentiel de gouvernance (governance) doit contenir les éléments suivants :

■Journal de décision : un journal de toutes les décisions architecturales significatives qui ont été prises dans l'organisation

Cela comprend généralement :

- Sélections de produits

- Justification des caractéristiques architecturales majeures des projets

- Écarts types

- Modifications du cycle de vie des normes

- Évaluations et approbations des demandes de changement

- Évaluations de réutilisation

■Évaluations de la conformité : aux étapes de contrôle clés de l'avancement d'un projet, un examen formel de l'architecture sera effectué

Cet examen permettra de mesurer la conformité du projet aux normes d'architecture définies. Pour chaque projet, ce journal doit inclure :

- Aperçu du projet

- Aperçu des progrès (échéancier, statut, problèmes, risques, dépendances, etc.)

- Listes de contrôle d'architecture complétées

- Évaluation de la conformité aux normes

- Actions recommandées

■Évaluations des capacités : en fonction de leurs objectifs, certains projets réaliseront des évaluations des capacités métier, informatiques ou architecturales.

Ces évaluations devraient être effectuées périodiquement et suivies pour garantir que des progrès appropriés sont réalisés. Ce journal doit inclure :

## Référentiel de gouvernance
## Dépôt d'architecture

- Modèles et modèles de référence pour l'exécution d'évaluations de capacités

- Évaluations des capacités commerciales

- Capacité informatique, maturité et évaluations d'impact

- Évaluations de la maturité de l'architecture

■Calendrier : le calendrier doit afficher un calendrier des projets en cours et des séances d'examen formelles à organiser pour ces projets.

■Portfolio de projets : le portefeuille de projets doit contenir des informations récapitulatives sur tous les projets en cours qui relèvent de la gouvernance (governance) de l'architecture, notamment :

- Le nom et la description du projet

- Portée architecturale du projet

- Rôles et responsabilités architecturaux associés au projet

■Mesure des performances : à partir d'une charte de la fonction architecture, un certain nombre de critères de performance seront généralement définis

Le journal de mesure des performances doit capturer les mesures relatives à la gouvernance (governance) du projet et toute autre mesure des performances liées à la charte d'architecture afin que les performances puissent être mesurées et évaluées sur une base continue.

## Le référentiel des exigences d'architecture

## Aperçu

Le référentiel des exigences (requirements) architecturales est utilisé par toutes les phases de l’ADM pour enregistrer et gérer toutes les informations pertinentes aux exigences (requirements) architecturales. Les exigences (requirements) répondent aux nombreux types d'exigences (requirements) d'architecture ; c'est-à-dire les exigences (requirements) stratégiques, de segment et de capacité qui sont les principaux moteurs de l'architecture d'entreprise.

Les exigences (requirements) peuvent être recueillies à chaque étape du cycle de développement de l'architecture et doivent être approuvées à travers les différentes phases et processus de gouvernance (governance).

La phase de gestion des exigences (requirements) est responsable de la gestion du contenu du référentiel d'exigences (requirements) d'architecture et de la garantie de l'intégrité de toutes les exigences (requirements) et de leur disponibilité pour l'accès par toutes les phases.

## Contenu du référentiel d'exigences d'architecture

Le référentiel d'exigences (requirements) architecturales contient les exigences (requirements) architecturales de l'état requis de l'entreprise à des moments particuliers. En raison du volume considérable et des divers besoins des parties prenantes tout au long du cycle de développement de l'architecture, les exigences (requirements) d'architecture sont divisées en trois niveaux de granularité :

1.
## Exigences en matière d'architecture stratégique
présenter une vue récapitulative à long terme des exigences (requirements) pour l’ensemble de l’entreprise.

Les exigences (requirements) de l'architecture stratégique identifient les exigences (requirements) opérationnelles et de changement pour l'établissement d'orientations au niveau de la direction.

## Dépôt d'architecture
## Le référentiel des exigences d'architecture

2.
## Exigences en matière d'architecture de segment
fournir des exigences (requirements) plus détaillées en matière de modèle opérationnel pour les domaines d'une entreprise.

Les exigences (requirements) d'architecture de segment peuvent identifier les exigences (requirements) au niveau du programme ou du portefeuille afin d'identifier et d'aligner une activité de changement plus détaillée.

3. Les exigences (requirements) d'architecture de capacité identifient les exigences (requirements) détaillées pour une unité de capacité particulière.

Les exigences (requirements) en matière d'architecture de capacités identifient les exigences (requirements) relatives aux lots de travaux et aux projets individuels devant être regroupés au sein de portefeuilles et de programmes gérés.

Les résultats commerciaux concernant les exigences (requirements) en matière d'architecture se refléteront dans le paysage des solutions au fil du temps. Lorsque cela se produit, les exigences (requirements) d'architecture sont respectées et archivées à des fins d'audit.

## Paysage des solutions

Le paysage des solutions contient les SBB qui prennent en charge les ABBS spécifiés, développés et déployés. Les éléments de base peuvent être des produits ou des services qui peuvent être catégorisés selon la catégorisation de l'Enterprise Continuum et/ou les spécifications ABB en tant que SBB stratégiques, de segment ou de capacité.

Les CFF peuvent également inclure des outils, des systèmes, des services et des informations qui décrivent les solutions concrètes qui peuvent être sélectionnées et leur fonctionnement. Par exemple, les modèles de référence spécifiques au fournisseur ou les niveaux 4 et 5 spécifiques au fournisseur de l'architecture de référence IT4IT seraient définis ici.

Toutefois, le paysage des solutions n’inclura pas le contenu des informations et des données produites par les solutions sélectionnées ; c’est la responsabilité des solutions elles-mêmes.

## Le référentiel d'entreprise

Bien que le référentiel d'architecture (architecture repository) contienne des informations concernant l'architecture d'entreprise et les spécifications et artefacts (artifacts) associés, il existe un nombre considérable de référentiels d'entreprise qui prennent en charge l'architecture à la fois à l'intérieur et à l'extérieur de l'entreprise.

Ceux-ci peuvent inclure des référentiels de développement, des environnements d'exploitation spécifiques, des instructions et des référentiels de gestion de configuration.

## Le référentiel d'entreprise
## Dépôt d'architecture

## Dépôts externes

## Modèles de référence externes

Il existe de nombreux modèles de référence industriels disponibles qui peuvent aider à comprendre le rôle et à développer les architectures de référence.

## Normes externes

Ceux-ci concernent l’industrie, les meilleures pratiques ou les normes formelles définies utilisées par les principales organisations. Les exemples incluent les normes ISO, IEEE et gouvernementales.

## Approbations du conseil d'architecture

Les décisions prises par le conseil d'architecture (architecture board) qui affectent l'Architecture d'Entreprise sont souvent consignées dans les procès-verbaux des réunions. Ces procès-verbaux sont souvent conservés dans des archives documentaires qui sont exclues du Référentiel Architecture pour des raisons légales ou réglementaires.

## Indice

ABB...................................................................................................................65, 79-80 Active Store.............................................................................................................90 Matrice acteur/rôle....................................................................................................46 ADM....................................................................................................................36, 82 Diagramme d'emplacement de l'application et de l'utilisateur.......................................55 Diagramme de communication de l'application....................................................55 Matrice d'interaction avec l'application....................................................55 Diagramme de migration de l'application....................................................................57 Catalogue du por tfolio d'applications...............................................................52 Application Diagramme de cas d'utilisation..................................................................56 Matrice d'application/données.............................................................................50 Matrice d'application/fonction.....................................................................54 Matrice d'application/organisation....................................................................53 Matrice d'application/technologie.....................................................................58 Normes d'application.....................................................................................102 artefact (artifact) architectural.....................................................................................31 concepts....................................................................................................31 artefacts (artifacts) d'architecture....................................................................................39 construction d'architecture.....................................................................................31 bloc.................................................................................80 Capacité de l'architecture..................................................................................97 Continuum de l'architecture..........................................................................80, 88 Contrat d'architecture.....................................................................................65 Document de définition de l'architecture..................................................66 livrables (deliverables) de l'architecture....................................................................63 Description de l'architecture.....................................................................................31 Paysage de l'architecture....................................................................................97-98 métamodèle (metamodel) d'architecture....................................................................................97 modèle d'architecture....................................................................................31 Architecture Principes............................................................................................67 référentiel d'architecture (architecture repository)............................................................................8, 68, 97 Référentiel d'exigences (requirements) d'architecture..................................................97, 104 Spécification des exigences (requirements) d'architecture....................................................68 Feuille de route de l'architecture.....................................................................69 vue de l'architecture...............................................................................................31 création....................................................................................................................35 exemples....................................................................................................................36 lignes directrices....................................................................................................34 architecture point de vue............................................................................................32 exemples............................................................................................................36 Vision de l'architecture.............................................................................................70 Diagramme des avantages....................................................................................61 éléments constitutifs.....................................................................................39, 79 caractéristiques....................................................................................................79 conception........................................................................................................82

## Indice

Catalogue des capacités métiers.................................................................45 Carte des capacités métiers..................................................................43, 49 moteurs métiers....................................................................................70 Diagramme des événements métiers....................................................................49 Diagramme de l'empreinte métier.....................................................................47 Catalogue de glossaires métiers.....................................................................46 objectifs commerciaux....................................................................................................70 Matrice d'interactions commerciales....................................................................46 Diagramme du modèle commercial....................................................................42 principes..................................................................................................70 Scénarios métier.................................................................................................70 Catalogue de services/fonctions métier.....................................................44 Diagramme de services/informations métier....................................................47 Normes métier....................................................................................102 Diagramme de cas d'utilisation métier.....................................................48 Calendrier.....................................................................................................................104 Architecture des capacités....................................................................................99 exigences (requirements) en matière d'architecture des capacités....................................105 Capacité Évaluation.................................................................................71, 103 Matrice de capacité/organisation..................................................................47 catalogue....................................................................................................................39 catalogues....................................................................................................................39 Demande de changement.....................................................................................................72 CMMI....................................................................................................................63 Architectures de systèmes communs.....................................................................89 Solutions de systèmes communs.....................................................................92 Plan de communication....................................................................................73 Évaluation de la conformité....................................................................73, 103 Diagramme de données conceptuelles..................................................................................51 concer n.............................................................................................................................33 concer ns....................................................................................................................31 Cadre de contenu....................................................................................1, 3-5, 9 Cadre de contenu et le TOGAF ADM....................................................7 Catalogue de contrats/mesures.....................................................................45 COTS.....................................................................................................................82 CRM...............................................................................................................................50 CRUD........................................................................................................................39 Diagramme de diffusion des données.............................................................................51 Matrice d'entité de données/fonction métier.....................................................50 Catalogue d'entités de données/composants de données.......................................49 Diagramme de cycle de vie des données.....................................................................52 Diagramme de migration des données..................................................................................52 Diagramme de sécurité des données.....................................................................................51 Normes de données..................................................................................................102 Journal de décision....................................................................................................103 livrables (deliverables)............................................................................................................64 Référentiel de déploiement....................................................................................97 Référentiel de conception détaillée....................................................................97 diagrammes.....................................................................................................................39 Catalogue de pilotes/buts/objectifs....................................................................43

## Indice

Energistique..................................................................................................................90 continuum d'entreprise (enterprise continuum)...............................................................................................8, 85 Diagramme de gérabilité d'entreprise.....................................................56 métamodèle (metamodel) d'entreprise (enterprise metamodel)....................................................................................3-4, 9 attributs.....................................................................................................15 détails....................................................................................................................11 entités....................................................................................................................12 vue d'ensemble....................................................................................................10 relations....................................................................................................25 vision.................................................................................................................9 Référentiel d'entreprise.................................................................................97, 105 Diagramme d'environnement.....................................................................................58 eTOM....................................................................................................................99 Architecture de base....................................................................................89 Solutions de base....................................................................................91 Diagramme de décomposition fonctionnelle....................................................47 Diagramme but/objectif/service métier....................................................48 Référentiel de gouvernance (governance).....................................................................97, 103 contenu de...............................................................................................103 III-RM....................................................................................................................89 Plan de mise en œuvre et de migration...............................................................74 Modèle de gouvernance (governance) de mise en œuvre....................................................................75 Architectures industrielles.....................................................................................90 Solutions industrielles....................................................................................92 carte d'informations.....................................................................................49 Catalogue d'interfaces..................................................................................................52 Architecture de référence IT4IT....................................................91, 99, 105 ITIL............................................................................................................................91 Catalogue d'emplacement.................................................................................................44 Diagramme d'emplacement..........................................................................................58 Diagramme de données logiques.....................................................................................51 matrices....................................................................................................................39 matrice.....................................................................................................................39 type de modèle.....................................................................................................32 MSP.....................................................................................................................................63 Diagramme de réseau et de communications..................................................................61 Informatique/matériel en réseau..................................................................................................63 Diagramme de décomposition de l'organisation.....................................60 Diagramme de décomposition de l'organisation.....................................48 Plan d'organisation...............................................................................49 Architectures spécifiques à l'organisation....................................................90 Solutions spécifiques à l'organisation.....................................................92 Catalogue d'organisations/acteurs.......................................................43 Modèle organisationnel.....................................................................................75 Mesure des performances....................................................................................104 Diagramme de décomposition de la plate-forme....................................................59 PMBOK..................................................................................................................63 PRINCE2....................................................................................................................63 Catalogue de principes....................................................................................................41 Diagramme de flux de processus.....................................................................................48 Diagramme de réalisation de processus/application....................................................56

## Indice

Processus/Événement/Contrôle/Catalogue de produits..................................................45 Diagramme de traitement..........................................................................................59 Diagramme de cycle de vie du produit.....................................................................48 Diagramme de contexte du projet....................................................................61 Portfolio du projet.....................................................................................104 Bibliothèque de référence.....................................................................................97, 99 Demande de travaux d'architecture.....................................................................76 Catalogue des exigences (requirements)....................................................................................61 Évaluation de l'impact des exigences (requirements)....................................................................76 Rôle catalogue............................................................................................................44 Matrice rôle/application...........................................................................................54 SBB........................................................................................................................77, 79, 81 Architecture de segment.....................................................................................................98 exigences (requirements) en matière d'architecture de segment....................................................105 Référentiel de gestion des services.....................................................97 SID....................................................................................................................................99 SMART....................................................................................................................................12 Diagramme de distribution de logiciels....................................................................57 Génie logiciel..................................................................................................................12 diagramme.................................................................................57 éléments constitutifs de la solution.............................................................................81 Diagramme conceptuel de la solution..................................................................42 Continuum des solutions....................................................................81, 91 Paysage des solutions..................................................................................97, 105 parties prenantes.......................................................................................................31 Catalogue des parties prenantes.....................................................................................42 Bibliothèque de normes.....................................................................97, 100, 102 normes, classification...............................................................................102 normes, cycle de vie............................................................................................101 normes, types de.................................................................................................101 Énoncé du travail d'architecture.....................................................................77 Architecture stratégique..................................................................................98 exigences (requirements) en matière d'architecture stratégique.......................................104 Matrice de stratégie/capacité.......................................................................47 Cadre d'architecture sur mesure.....................................................................78 Catalogue du portefeuille technologique.....................................................................58 Normes technologiques....................................................................................102 Normes technologiques..................................................................................102 catalogue.................................................................................57 TM For um.................................................................................................................99 TOGAF ADM.....................................................................................................63, 93 TOGAF TRM..................................................................................................................89 Diagramme de la chaîne de valeur....................................................................................42 Catalogue de la chaîne de valeur.....................................................................................45 Carte de la chaîne de valeur.....................................................................................43, 49 Catalogue des étapes de la chaîne de valeur.....................................................46 Chaîne de valeur/capacité.......................................................................46 matrice................................................................................47
