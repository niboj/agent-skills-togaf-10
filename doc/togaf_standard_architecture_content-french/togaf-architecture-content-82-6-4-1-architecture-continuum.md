# 6.4.1 Continuum architectural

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
