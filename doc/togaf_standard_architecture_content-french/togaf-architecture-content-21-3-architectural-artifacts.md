# 3 Objets architecturaux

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

Vues, ​​outils et langues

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
