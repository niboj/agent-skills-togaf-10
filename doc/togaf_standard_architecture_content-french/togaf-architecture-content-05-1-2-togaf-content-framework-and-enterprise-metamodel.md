# 1.2 Cadre de contenu TOGAF et métamodèle d'entreprise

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
