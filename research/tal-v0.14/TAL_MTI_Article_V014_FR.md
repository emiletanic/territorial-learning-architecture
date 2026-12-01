# Et si un territoire apprenait à devenir plus intelligent ?

[English full-text edition](TAL_MTI_Article_V014_EN.md) · [PDF français — édition de référence](https://github.com/emiletanic/territorial-learning-architecture/releases/download/tal-v0.14/TAL_MTI_article_scientifique_V014.pdf) · [Dossier scientifique](../README.md)

### Apprentissage par simulation (Game Learning), capital cognitif territorial, méta-apprentissage et organisation collective : une étude exploratoire du projet Martinique Territoire Intelligent

Émile TANIC

30 novembre 2026  •  Manuscrit de recherche exploratoire — V0.14

### Résumé

Cet article étudie l’apprentissage territorial autonome (TAL), inspiré du projet Martinique Territoire Intelligent (MTI). Douze bancs synthétiques examinent la maîtrise de jeux, la production de capacités, le transfert, le méta-apprentissage et l’organisation de la circulation des connaissances. Les moteurs statistiques sectoriels atteignent 99,14–99,32 % de solutions exactement optimales dans des modèles fidèles, mais 26,31–41,58 % dans des modèles biaisés ; il ne s’agit pas d’un autojeu neuronal. Dans un graphe élargi, la valeur nette du seul périmètre des interventions est de 3 378,5 unités synthétiques pour P5, contre 1 042,6 pour P0, 1 333,0 pour P1 et 3 404,4 pour P4R (écart −25,9, non significatif). Des réplications sur 80 nouveaux mondes par régime confirment l’avantage cognitif du transfert et, sur vingt ans, un écart net P5−P1 de +79,70 unités en contexte apparenté, +28,21 après rupture et −54,02 sans structure commune forte. Un nouveau banc organisationnel, à méthodes, ciblage et règles de réinvestissement identiques, confronte P5 à une référence conventionnelle renforcée (P1R) et à une organisation fédérée (P1F) sur 4 000 mondes de test. Aux coûts centraux, les politiques sélectionnées privilégient l’apprentissage local ; P5 perd environ 72 unités face à P1R. Dans une sensibilité exploratoire à coûts organisationnels divisés par quatre et partage actif, P5 gagne 29,52 unités sur P1R et 7,04 sur P1F lorsque tous les problèmes ont une structure commune. Ces résultats identifient les conditions de valeur de l’apprentissage organisé ; ils ne démontrent ni la rentabilité réelle de MTI ni un effet sur le PIB.

Mots-clés : intelligence territoriale ; apprentissage par simulation ; modèles du monde ; capital cognitif ; transfert ; méta-apprentissage ; mutualisation ; Monte-Carlo ; Martinique.

### Abstract

This paper studies Territorial Autonomous Learning (TAL), inspired by the Martinique Territoire Intelligent (MTI) project. Twelve synthetic benchmarks examine game mastery, capability production, transfer, meta-learning and knowledge-sharing organization. Statistical sectoral engines achieve 99.14–99.32% exact decisions in faithfully specified models but 26.31–41.58% in biased ones; this is not neural self-play. In an expanding capability graph, net value within the simulated intervention scope is 3,378.5 synthetic units for P5 versus 1,042.6 for P0, 1,333.0 for P1 and 3,404.4 for P4R (−25.9, not statistically significant). Replications on 80 new worlds per regime confirm the cognitive advantage of transfer and, over twenty years, a P5−P1 net difference of +79.70 units in related contexts, +28.21 after structural change and −54.02 without strong common structures. A new organizational benchmark, with identical learning methods, targeting and reinvestment rules, compares P5 with a strengthened conventional reference (P1R) and a federation (P1F) on 4,000 test worlds. At central costs, selected policies favor local learning; P5 loses about 72 units relative to P1R. In an exploratory sensitivity analysis with active sharing and organizational costs reduced fourfold, P5 gains 29.52 units over P1R and 7.04 over P1F when all tasks share common structures. These findings identify conditions under which organized learning may create value, not evidence of real-world MTI profitability or GDP effects.

Keywords: territorial intelligence; simulation-based learning; world models; cognitive capital; transfer; meta-learning; knowledge sharing; Monte Carlo; island development.

## Guide de lecture et portée de l’étude

Ce manuscrit forme une étude unique dont les douze bancs répondent à des questions différentes. Les premiers contrôles explorent la possibilité de produire des capacités ; les derniers éprouvent l’efficacité de l’apprentissage, la valeur nette et l’organisation à puissance cognitive comparable. Une lecture limitée aux premiers résultats ou au seul graphe de capacités ne permet donc pas d’évaluer l’hypothèse centrale. Les contre-exemples, les réplications et les comparateurs exigeants se trouvent notamment dans les sections 11 à 13.

| Sections / bancs | Question évaluée | Résultat à confronter aux limites |
| --- | --- | --- |
| 1–4 / S1 | Fondements, comparateurs et premiers contrôles | Patrimoine de capacités, transfert et préentraînement ; limites des proxies. |
| 5–6 / S2 | Apprentissage sectoriel et décisions à espace fixe | Fidélité vs biais ; P5 peut créer plus de brut mais moins de net que P3C. |
| 7–10 / S3–S7 | Graphes, interdépendances, trajectoires, expertise | Frontière des possibles ; écart non significatif P5/P4R ; intérêt conditionnel du MIN. |
| 11.1–11.5 / S8–S9 | Productivité et résilience cognitives | Qualité, exactitude et budgets distincts ; transfert négatif possible. |
| 11.6–11.10 / S10–S11 | Économie du réinvestissement et sélection | Bilan positif ou négatif selon contexte, prix et coûts d’entraînement. |
| 12 / réplications et S12 | Robustesse, comparaison P1R et P1F | 80 nouveaux mondes par régime pour les trajectoires reprises ; 4 000 mondes S12 ; résultat principal défavorable. |
| 13–14 | Discussion, falsification et conclusions | Aucune extrapolation au PIB ; articulation avec les futures expérimentations réelles. |

*Repères de lecture — Les résultats des bancs ne sont ni additifs ni des prévisions du développement réel.*

Conventions de lecture : P0 et P1 sont des références sans infrastructure MTI, P1R une référence conventionnelle renforcée, P1F une forme intermédiaire fédérée, P3C/P4/P4R des contrôles d’architecture collective et P5 une famille de variantes enrichies. Les codes ne désignent pas des systèmes entièrement implémentés à l’identique dans tous les bancs. La table de traçabilité finale associe chaque section aux fichiers et procédures reproductibles.

## 1. Introduction : du territoire assisté au territoire apprenant

La Martinique est un territoire insulaire français de la Caraïbe. Le Livre blanc Et si l’IA pouvait rendre un territoire plus intelligent ? [15, p. 5–19] propose d’en faire le premier démonstrateur du Territoire Insulaire Intelligent et Apprenant (TIIA). Martinique Territoire Intelligent (MTI) désigne le projet territorial qui porte cette ambition : transformer les contraintes insulaires en capacités durables, améliorer les services et la qualité de vie, préserver la biosphère et créer des revenus extérieurs. L’IA est une infrastructure cognitive transversale, non la finalité du projet ni une autorité centrale.

Le Livre blanc articule six couches : modèle de développement insulaire, IA transversale, territoire apprenant, Laboratoire Territorial Auto-Apprenant (LTAA), intelligence collective distribuée incluant le Martinique Intelligence Network (MIN), et doctrine de souveraineté, de frugalité, de réversibilité et de respect du vivant [15, p. 5]. L’apprentissage est cumulatif lorsque chaque projet laisse une capacité résiduelle : méthode, outil, compétence, protocole ou connaissance réutilisable. L’architecture de recherche ouverte TLA (Territorial Learning Architecture) [16] prolonge ce cadre par deux règles : orienter l’acquisition des preuves selon le besoin (Adaptive Evidence Routing, AER) et examiner les différences de contexte avant de réutiliser l’expérience (Context-Aware Experience Reuse, CAER).

Un territoire ne devient pas intelligent par le seul fait que ses acteurs utilisent des outils d’intelligence artificielle. Cent professionnels équipés de la même IA conservent leurs compétences et peuvent chacun améliorer leurs méthodes ; ils ne constituent pas pour autant un patrimoine commun de modèles, de procédures et de stratégies. MTI vise à organiser ce patrimoine et à le mettre à disposition des acteurs, sans se substituer à leurs responsabilités.

### 1.1. Une architecture additive

Si S₀ est l’ensemble des solutions conventionnelles et S₁ celui des solutions accessibles avec l’IA individuelle, S₀ ⊆ S₁. Un dispositif collectif ajoute à son tour des possibilités. À contraintes et objectif identiques, le maximum théorique sur un ensemble élargi ne diminue pas. Mais une décision prise sur des estimations imparfaites et grevée de coûts peut produire un gain net négatif. L’étude distingue donc potentiel, valeur brute réalisée et valeur nette.

### 1.2. Questions de recherche

La question n’est pas seulement de savoir si les outils d’IA améliorent les décisions actuelles : une architecture organisée peut-elle acquérir des compétences transférables, les maîtriser plus rapidement et les réutiliser pendant toute la durée de développement du territoire ?

Dans cette étude, l’hypothèse principale est que la production organisée de capacités peut améliorer simultanément la qualité des interventions, leur coût de résolution et l’étendue des possibilités futures. Les questions portent sur la maîtrise de jeux nouveaux, l’effet des interdépendances, le déplacement de la frontière économique, l’apport marginal de l’expertise extérieure, la productivité et la résilience des apprentissages, ainsi que l’intérêt propre de l’organisation du partage lorsque les acteurs disposent de méthodes et de règles d’investissement identiques. Les expériences distinctes comportent des contrôles et des résultats négatifs explicites.

Le contrefactuel territorial pertinent n’est pas un système conventionnel immobile : les acteurs actuels gardent leurs compétences, coopèrent, innovent et peuvent utiliser des IA de plus en plus performantes. Trois questions de comparaison doivent être distinguées. Premièrement, P0/P1–P5 explore l’intérêt potentiel d’un passage à MTI. Deuxièmement, P3C–P4–P4R–P5 étudie la contribution marginale de mécanismes collectifs. P4R est déjà une architecture partielle de MTI, et non une équipe simplement mieux équipée. Troisièmement, S12 (section 12) confronte une organisation conventionnelle renforcée P1R, une fédération P1F et des variantes territoriales à algorithme, ciblage et règle de réinvestissement identiques. Il isole un mécanisme d’organisation, non la valeur de MTI dans son intégralité. Ces comparaisons complémentaires sont nécessaires ; aucune n’est à elle seule une estimation de la trajectoire réelle de la Martinique.

## 2. Architecture et principes d’apprentissage

TAL (Territorial Autonomous Learning, apprentissage territorial autonome) est l’extension expérimentale étudiée ici. Le tableau distingue le socle du Livre blanc [15, chap. 3–9, 14–15] des prolongements de recherche. Le LTAA et le MIN ne constituent ni une administration autonome ni un dispositif de retour physique de la diaspora.

*Tableau 1 — Composantes fonctionnelles de MTI.*

| Composante | Fonction dans MTI |
| --- | --- |
| MIN — Martinique Intelligence Network | Interface de micro-expertise du LTAA : mobiliser des volontaires de la diaspora et des partenaires sur des missions courtes, contextualisées, avec règles de confidentialité et de rémunération adaptées. |
| LTAA — Laboratoire Territorial Auto-Apprenant | Moteur opérationnel distribué : expliciter l’incertitude, choisir la prochaine micro-expérience, mesurer et compiler les acquis sous contrôle humain. |
| Compilateur de connaissances | Structurer les preuves, synthèses et expériences avec leur provenance ; détecter contradictions et obsolescence. |
| Compilateur de contextes | Identifier les conditions de réutilisation, adapter ou réexpérimenter ; éviter de gommer les particularités des acteurs. |
| TWM — Territorial World Model (modèle du monde territorial) | Relier les modèles techniques et économiques ; simuler les conséquences des interventions et représenter leurs incertitudes. |
| IA générative / LLM (grand modèle de langage) | Mobiliser les connaissances préentraînées, générer des hypothèses et du code, aider à construire des modèles. |
| Game Learning | Apprendre des stratégies par exploration répétée d’environnements virtuels. |
| Gouvernance humaine | Définir les objectifs, contraintes, droits et règles de validation ; autoriser les décisions réelles. |

Le compilateur de capacités territoriales, défini au chapitre 8 du Livre blanc, transforme les expériences en actifs documentés et réutilisables : hypothèses, sources, protocole, résultats, erreurs, coûts, compétences, logiciels, maintenance et conditions de réplication. Les compilateurs de connaissances et de contextes en précisent ici les fonctions cognitives, en lien avec TLA ; le modèle du monde et le Game Learning constituent les extensions étudiées.

### 2.1. Des patrimoines complémentaires

La mémoire des preuves conserve les sources ; la mémoire compilée organise les connaissances ; la mémoire expérientielle conserve les interventions et résultats. Le graphe territorial relie acteurs, processus et capacités ; les jumeaux de problème servent à éprouver la transférabilité [15, chap. 25–26]. TAL associe à ces mémoires des actifs exécutables : modèles, stratégies et méthodes d’apprentissage. Chaque actif doit posséder un domaine de validité, une version et des preuves de performance. La chaîne de production devient : problème → incertitude → micro-expérience → apprentissage → capacité → solution reproductible → valeur.

Le principe AI Native, au sens du Livre blanc, consiste à intégrer les possibilités et les limites de l’IA dès la conception d’un processus, puis à choisir les outils adaptés ; il ne signifie pas recourir à l’IA dans chaque opération. Une solution mathématique exacte, une procédure métier ou une observation physique peut être préférable. Le LTAA est le dispositif qui organise cette sélection, la production de connaissances et les expériences ; le MIN est un réseau de micro-missions à la demande et non un programme de retour de la diaspora. Le modèle du monde territorial est une fédération de modèles révisables, pas un double numérique omniscient.

## 2.2. De l’intelligence artificielle à l’apprentissage territorial

Les modèles génératifs préentraînés peuvent mobiliser des connaissances générales et s’adapter à des exemples fournis dans le contexte [1]. AlphaZero apprend des stratégies à travers l’autojeu dans des environnements dont les règles sont disponibles [2]. MuZero apprend une représentation des dynamiques utile à la planification [3] ; Dreamer apprend des comportements à partir de futurs imaginés dans un modèle du monde [4]. Ces résultats inspirent TAL, mais ne démontrent ni la résolution parfaite des échecs ni l’optimalité universelle d’un système territorial.

Le transfert d’apprentissage [5] permet de réutiliser les acquis d’un problème sur un autre, sous réserve de compatibilité des contextes. Des modèles multi-agents sont également explorés pour des problèmes de politique économique [6]. Le biais des modèles de simulation constitue néanmoins une difficulté fondamentale [7].

### 2.3. Transposer l’autojeu sans assimiler le territoire à un jeu

Les états d’un environnement territorial sont des configurations de ressources, d’infrastructures, de besoins et de contraintes. Les actions sont des portefeuilles d’interventions ; les transitions décrivent leurs conséquences ; l’objectif est une fonction de valeur ou un ensemble de critères. Contrairement aux échecs, les règles sont incomplètes, évolutives, et les objectifs collectifs ne se résument pas toujours à un score unique. La recherche d’un optimum doit donc rester subordonnée à des contraintes de sécurité, de droit et de service.

AlphaZero a été entraîné en environ neuf heures pour les échecs, douze heures pour le shogi et treize jours pour le go dans l’expérience publiée en 2018 [2], avec d’importants moyens de calcul. Il n’a pas démontré que chaque coup est optimal. Le principe transposable est la compression du temps d’apprentissage par simulation, pas une garantie universelle d’optimalité.

### 2.4. Trois horloges distinctes

Le temps informatique concerne l’entraînement et l’exploration virtuelle ; le temps de validation concerne les données, les observations et les vérifications expertes ; le temps territorial concerne les investissements, les changements institutionnels et leurs conséquences. Les vingt ans étudiés doivent représenter la période pendant laquelle le territoire bénéficie des capacités acquises, et non une durée imposée à leur apprentissage. Certaines capacités pourraient être préparées avant la mise en service. D’autres resteront conditionnées par des observations longues ou rares.

La préparation peut précéder l’exploitation : capitaliser les expériences mondiales, construire des simulateurs, entraîner les moteurs spécialisés et vérifier leurs capacités sur des données indépendantes.

### 2.5. Maîtrise et valeur de l’information

Une capacité opérationnelle est une méthode de résolution dont le domaine d’application, la performance, les contraintes et la reproductibilité ont été vérifiés. Dans un problème fini à règles exactes, une méthode exacte peut garantir la meilleure solution admissible. Dans un environnement ouvert, elle doit être évaluée sur des cas nouveaux et sous des changements de contexte. Une capacité n’est donc pas une simple réponse générée par un LLM, mais un actif réutilisable : logiciel, modèle, politique, protocole ou combinaison de ces éléments.

Une consultation ou une expérimentation doit être justifiée par sa capacité attendue à améliorer une décision. La valeur attendue de l’information se définit comme l’amélioration espérée de la décision après observation, diminuée du coût d’acquisition et de validation. Une meilleure prédiction n’est pas nécessairement une meilleure décision. Une architecture réellement additive conserve une stratégie de référence et peut renoncer à une proposition insuffisamment validée.

L’Indice de Rendement d’Apprentissage Territorial (IRAT) [15, chap. 7] compare information, valeur publique, capacité durable et transfert aux coûts, au temps humain, au risque et à l’irréversibilité. Ses pondérations relèvent des responsables humains ; il ne s’agit pas d’un indice étalonné. Le LTAA peut ainsi proposer l’arrêt ou la réallocation des recherches.

Le terme Game Learning désigne ici une démarche de construction, d’entraînement, de validation puis de réutilisation de jeux spécialisés ; il ne désigne pas un algorithme standardisé. Les méthodes effectivement testées sont principalement l’apprentissage statistique de fonctions de valeur, la recherche combinatoire, la programmation dynamique, l’échantillonnage actif et la mémoire de stratégies. Le méta-apprentissage, ou apprentissage des méthodes d’apprentissage à partir de plusieurs tâches, fait l’objet d’un champ de recherche distinct [24]. L’analogie avec AlphaZero est donc une inspiration de conception, non une identité algorithmique. Aucun des bancs ne réalise un autojeu neuronal compétitif, un entraînement de réseau profond de type AlphaZero ou un test d’un LLM compilateur complet. La comparaison avec des solveurs exacts est indispensable : voir notamment section 8.1.

## 3. Capital cognitif et mécanismes de création de valeur

Considérons deux étudiants qui viennent d’obtenir un baccalauréat scientifique et présentent initialement des niveaux comparables. Le premier prépare un DUT en hydraulique. Le second suit une classe préparatoire scientifique de haut niveau, puis l’École polytechnique et l’École centrale de Paris avec une spécialisation en hydraulique. Cette comparaison illustrative ne préjuge pas de la valeur individuelle des diplômés : elle montre comment le contenu, l’intensité et l’organisation d’un cursus peuvent conduire à des capacités différentes de modélisation, de résolution de problèmes complexes et d’acquisition de nouveaux savoir-faire. Deux territoires initialement comparables pourraient de même diverger si l’un organise systématiquement son apprentissage. Une capacité maîtrisée doit ensuite être réutilisable sans reprendre intégralement son acquisition, sous réserve de validité du contexte.

### 3.1. Élargir le champ des possibles

Deux mécanismes de création de valeur doivent être distingués. Le premier consiste à sélectionner une meilleure solution dans un ensemble déjà accessible. Le second consiste à construire de nouvelles possibilités : méthodes, services, combinaisons de ressources ou activités rendues réalisables par des capacités acquises précédemment. L’optimum sur un ensemble de solutions élargi ne peut pas diminuer à contraintes et objectifs identiques, mais la recherche, la validation et la mise en œuvre ont un coût et peuvent échouer. La supériorité nette reste donc une question empirique.

Un modèle qui confronte pendant vingt ans nos deux diplômés aux seules pertes de charge dans une canalisation peut faire disparaître l’avantage du cursus le plus approfondi. Pour éprouver la différence de capacités, il faut introduire des problèmes de réseau, d’optimisation, de simulation, de conception et de recherche. De même, un territoire qui apprend doit pouvoir exploiter ses acquis sur des problèmes nouveaux, et non seulement répéter plus efficacement les mêmes choix.

L’espace des possibilités est représenté par un graphe : une capacité validée peut être utilisée seule, associée à d’autres ou devenir le prérequis d’une nouvelle capacité. L’accès à un problème avancé dépend du patrimoine effectivement disponible. Le graphe potentiel est commun à toutes les architectures ; aucune ne reçoit de droit exclusif à l’innovation. Le graphe effectivement accessible évolue avec leurs apprentissages. Ce principe constitue une traduction opérationnelle, encore partielle, du graphe territorial et des jumeaux de problème proposés par le Livre blanc [15, chap. 25–26].

### 3.2. Sept sources de valeur à distinguer

*Tableau 2 — Mécanismes de différenciation des architectures (description fonctionnelle, non résultat expérimental).*

| Mécanisme | P0 | P1 | P3C | P4 | P4R | P5 |
| --- | --- | --- | --- | --- | --- | --- |
| Mutualisation des connaissances | Usuelle | Usuelle | Organisée | Organisée | Organisée | Organisée |
| Coordination des acteurs | Existante | Existante | Renforcée | Renforcée | Renforcée | Renforcée |
| Game Learning territorial intensif | Non | Non intégré | Limité | Oui | Oui | Oui |
| Expertise extérieure | Usuelle | Usuelle | Usuelle | Usuelle | Usuelle | MIN sélectif |
| Programmation des apprentissages | Usuelle | Individuelle | De base | De base | Stratégique | Adaptative |
| Transfert intersectoriel des capacités | Possible | Possible | Possible | Possible | Possible | Compilé et adaptatif |
| Production de capacités et réinvestissement | Possible | Possible | Possible | Possible | Organisé | Organisé et méta-appris |

*P0 et P1 représentent les références sans dispositif MTI (tableau 6). « Usuelle » ou « existante » signifie que le territoire dispose déjà de coopérations et de mécanismes de capitalisation ; ces facultés ne sont pas supprimées dans les références. La différence porte sur l'organisation et l'intégration systématiques. P5 désigne une architecture de recherche enrichie, non un système déjà déployé ; le MIN peut ne pas être activé. P5 sans MIN conserve les fonctions cognitives avancées de P5, à l'exception de ce réseau. P1R et P1F sont deux références organisationnelles distinctes, introduites dans le banc S12 avec une technologie d’apprentissage commune et des échanges professionnels renforcés ; elles ne sont pas assimilées à des versions dégradées de P5 (tableau 6 et section 12.5).*

Le comparateur doit rester exigeant : un système mutualisé et équipé d’un moteur de calcul peut aussi programmer sa recherche, réinvestir ses gains et solliciter des experts. P4R reçoit la même règle de ciblage et de réinvestissement que P5 dans le graphe élargi ; l’écart entre eux isole certains apports marginaux du transfert et de l’expertise organisée. Mais ce contrôle ne remplace pas une référence sans infrastructure territoriale MTI. S10b teste aussi un taux de réinvestissement identique pour toutes les architectures ; S12 impose un moteur d’apprentissage, un budget de base, un ciblage et un réinvestissement communs à P1R, P1F et aux variantes territoriales. Le test vise ainsi à séparer la valeur d’organisation de la puissance algorithmique, sans attribuer de taux de réussite supérieur a priori.

### 3.3. Interdépendances : eau, énergie et logistique

Dans les trois cas martiniquais, la capacité résiduelle importe autant que le résultat du premier projet. Une méthode de détection d’anomalies, par exemple, n’est pas nécessairement propre à l’eau ; des principes communs peuvent être transférés, mais la physique des réseaux et les critères de sécurité doivent être vérifiés. Le modèle vise une succession de programmes, sans imposer leur ordre réel ni supposer que tout transfert réussira.

*Tableau 3 — Exemples de programmes d’acquisition et de combinaison des capacités.*

| Programme | Capacité nouvelle et possibilités ouvertes |
| --- | --- |
| 1. Eau | Détection de pertes, diagnostic de réseau, maintenance prédictive et planification des interventions. Ces méthodes laissent des logiciels, des procédures et des compétences documentés. |
| 2. Énergie | Réutilisation possible des outils de prévision, d’analyse des réseaux et de maintenance ; nouveaux modèles propres au stockage et à la continuité électrique. |
| 3. Logistique alimentaire | Réutilisation des capacités d’ordonnancement, de prévision et de maintenance pour gérer les stocks, les équipements et les chaînes du froid. |
| 4. Optimisation intersectorielle | Combiner prévisions énergétiques, pompage, besoins agricoles, transport et réfrigération ; tester les synergies et les arbitrages, et préserver les niveaux de service. |
| 5. Valeur extérieure | Après validation locale, proposer des logiciels, formations, services d’ingénierie et méthodes transférables à d’autres îles ; vérifier la demande et les coûts de commercialisation. |

Ainsi, une capacité de gestion de la demande électrique pourrait permettre de décaler certains pompages et certaines charges de réfrigération en fonction de contraintes de réseau et de stockage, sous réserve des exigences sanitaires et de continuité du service. Le bénéfice éventuel provient de la combinaison de capacités, et non de la simple addition de leurs gains sectoriels. Le graphe expérimental représente des prérequis intersectoriels ; il ne calcule pas les bilans physiques de ces infrastructures ni les revenus d’exportation.

### 3.4. MIN et LTAA : apprendre ce qui change les possibilités d’action

Le Martinique Intelligence Network (MIN) n’est pas un simple fournisseur d’observations supplémentaires. Dans le Livre blanc, il permet au Laboratoire Territorial Auto-Apprenant (LTAA) de mobiliser des compétences rares par des micro-missions bornées. Une contribution pourrait apporter une méthode de calcul, un protocole, un code, une expérience extérieure ou un modèle scientifique dont l’existence était inconnue des équipes locales. Elle pourrait ainsi éviter de longues recherches ou rendre une famille de solutions accessible. Elle peut aussi induire un transfert négatif si les mécanismes du contexte source ne sont pas valides en Martinique.

L’Indice de Rendement d’Apprentissage Territorial (IRAT) [15, chap. 7] apporte le cadre de sélection : considérer le gain d’information, la valeur publique, la capacité durable et les perspectives de transfert au regard du coût, du temps humain, des risques et de l’irréversibilité. Dans les tests qui suivent, deux approximations sont étudiées séparément : une priorité de recherche tenant compte des descendants dans le graphe ; une sélection adaptative entre recherche supplémentaire et expertise extérieure selon leurs bénéfices effectivement observés. Ces heuristiques ne constituent pas une mesure scientifique complète de l’IRAT.

### 3.5. Le capital cognitif territorial

Les travaux sur le changement technologique endogène de Romer [17] montrent le rôle des connaissances comme facteur de production partiellement non rival ; la capacité d’absorption de Cohen et Levinthal [18] souligne la dépendance de l’assimilation des connaissances extérieures aux acquis antérieurs ; les capacités dynamiques de Teece et al. [19] rendent compte de la faculté d’intégrer, de construire et de reconfigurer des compétences. Weitzman [20] formalise une logique de croissance par recombinaison d’idées. Ces résultats théoriques motivent l’hypothèse de capital cognitif territorial, sans démontrer son rendement dans le cas martiniquais.

*Tableau 4 — Les cinq formes complémentaires de capital territorial.*

| Patrimoine | Contenu |
| --- | --- |
| Capital physique | Équipements, réseaux et infrastructures. |
| Capital humain | Compétences, qualifications, expérience et savoir-faire. |
| Capital informationnel | Données, preuves, connaissances documentées. |
| Capital cognitif | Modèles exécutables, algorithmes, stratégies, méthodes de résolution et d’apprentissage validées. |
| Capital organisationnel | Coopérations, processus, institutions et réseaux d’expertise. |

Le capital cognitif K(t) est mieux représenté comme un ensemble de capacités documentées, versionnées et reliées que comme une quantité homogène. Pour l’indicateur de stock, on peut écrire K(t+1) = K(t) + A(t) − D(t), où A(t) représente les acquisitions et revalidations et D(t) les retraits ou pertes de validité. Pour une capacité candidate j, l’ensemble de ses prérequis doit être disponible. Le nombre de capacités ne mesure pas leur valeur à lui seul ; une capacité peu coûteuse, à fort potentiel de transfert, peut avoir plus de valeur que plusieurs capacités étroites. Le réinvestissement peut accroître A(t) ; il n’est pas une garantie de productivité croissante.

Le compilateur de capacités doit préserver les résultats négatifs, les coûts, les conditions de réutilisation et les exigences de maintenance. La boucle économique recherchée devient : capital cognitif disponible → résolution de problèmes → acquisitions validées → combinaison et transfert → nouvelles possibilités → valeur → réinvestissement. Les coûts d’obsolescence et de maintenance sont essentiels : une capacité retirée à la suite d’un changement de contexte ne doit plus être comptée comme immédiatement opérationnelle.

### 3.6. Quatre indicateurs et hypothèses falsifiables

*Tableau 5 — Indicateurs de progression du capital cognitif.*

| Indicateur | Mesure expérimentale et hypothèse |
| --- | --- |
| Patrimoine de capacités | Nombre de familles satisfaisant le critère commun de validation ; évolution à 5, 10, 15 et 20 ans. H1 : le stock accessible diverge dans un environnement non saturé. |
| Complexité accessible | Niveau des problèmes traités rapporté à toutes les demandes ; couverture des demandes. H2 : les acquis débloquent des problèmes plus complexes. |
| Productivité de l’apprentissage | Validations nouvelles par unité de dépense directe d’apprentissage (tests, calcul, expertise, validation). H3 : cette productivité peut augmenter, mais doit être mesurée, non postulée. |
| Valeur économique nette | Valeur brute des interventions diminuée des charges mesurées, en niveau annuel et cumulé. H4 : les gains supplémentaires dépassent les coûts marginaux. |

Les quatre hypothèses ne sont pas équivalentes. Un système peut construire davantage de capacités en dépensant davantage, sans devenir plus productif par unité de coût. Il peut aussi améliorer la qualité de décisions complexes sans accroître immédiatement la production. Le programme expérimental doit donc conserver les quatre mesures séparément.

Une cinquième mesure complète ces quatre indicateurs : le coût moyen d’acquisition d’une capacité de qualité et de complexité comparables. L’évolution du coût, combinée à l’évolution de la valeur nette, permet de distinguer croissance par augmentation des moyens et croissance par amélioration de l’efficacité des apprentissages.

## 4. Méthodes : comparateurs, indicateurs et premiers contrôles

L’étude suit une démarche de recherche par conception et expérimentation. Chaque banc représente une partie de l’architecture TAL dans un environnement synthétique contrôlé. Les paramètres économiques et les ressources sont communs entre méthodes à l’intérieur d’un même banc lorsque la comparaison vise une contribution marginale. Les mondes, contextes et tirages de bruit sont appariés lorsque le programme le permet. Les graines, programmes, résultats bruts et notices de reproduction sont fournis en matériel supplémentaire. Les différences de construction entre bancs sont explicitées ; aucune addition des gains n’est licite.

*Tableau 6 — Nomenclature des architectures expérimentales.*

| Code | Nature de l’organisation territoriale | Fonction scientifique |
| --- | --- | --- |
| P0 | Acteurs humains, organisation conventionnelle et outils classiques. | Référence sans IA ; heuristiques ou modèles sectoriels. |
| P1 | Acteurs humains augmentés par des IA individuelles, sans dispositif collectif MTI. | Référence d’évolution sans MTI. |
| P1R (S12) | Acteurs et IA, apprentissage local performant, six relations professionnelles dont trois intersectorielles ; ciblage et réinvestissement identiques aux autres formes. | Référence conventionnelle renforcée ; isole la valeur de l’infrastructure commune à méthodes égales. |
| P1F (S12) | Acteurs et IA, mutualisation dans une fédération de filière et liens professionnels intersectoriels. | Forme intermédiaire d’organisation ; comparaison des échelles de mutualisation. |
| P3C | Acteurs humains et IA ; mémoire et connaissances mutualisées, coordination. | Première architecture partielle de MTI. |
| P4 | P3C + apprentissage intensif par simulation et recherche de stratégies. | Isoler l’apport du Game Learning. |
| P4R | P4 + programmation stratégique, réinvestissement ou calibration selon le banc. | Comparateur organisationnel et algorithmique exigeant. |
| P5 sans MIN | P4R + compilation, transfert ou méta-apprentissage avancés. | Isoler les fonctions cognitives avancées. |
| P5 / P5 prudent | Architecture intégrée expérimentale, incluant selon le banc le MIN et un repli vers P4R. | Évaluer les extensions et leur activation sélective. |

*Les codes renvoient à des approximations algorithmiques dont le détail varie par expérience. Les comparaisons de fidélité (par exemple P4 fidèle contre P5 imparfait) ne sont pas des comparaisons globales des architectures. Toutes les architectures conservent conceptuellement l’intelligence humaine et les responsabilités des acteurs. P0/P1/P1R représentent des organisations sans infrastructure territoriale MTI, P1F une forme fédérée intermédiaire, et P3C à P5 des fonctions collectives partielles ou intégrées. Le caractère additif décrit une cible architecturale, non une inclusion intégralement réalisée dans chaque banc.*

Tous les comparateurs sont implémentés par des algorithmes dans les bancs synthétiques : aucune performance de P0, P1 ou P1R ne constitue une mesure directe d’une équipe humaine réelle. P1R et P1F sont testés dans S12 et ne sont pas rétrospectivement attribués aux bancs antérieurs.

![Figure architecture](figures/figure-077-FR.png)

*Schéma de synthèse — Échelle additive des fonctions MTI. Les références P0 et P1 sont les points de départ de cette famille ; les branches P1R et P1F, alternatives d’organisation, sont détaillées dans la section 12 et la figure 27.*

Lecture textuelle du schéma : P0 (organisation conventionnelle) → P1 (+ IA individuelles) → P3C (+ organisation collective des connaissances) → P4 (+ Game Learning) → P4R (+ programmation stratégique et réinvestissement) → P5 sans MIN (+ compilation avancée, transfert et méta-apprentissage) → P5 (+ recours sélectif au MIN). Toutes les étapes conservent le socle humain. Les deux premières décrivent des références sans MTI ; les suivantes représentent des architectures partielles ou intégrées de MTI. Les variantes P1R (réseau professionnel renforcé) et P1F (fédération) ne constituent pas des étapes imposées de cette échelle : elles sont des alternatives institutionnelles étudiées à puissance cognitive identique dans S12.

L’objectif scientifique est de comparer des architectures imbriquées. Si S₄R ⊆ S₅, à état, objectif, contraintes et coûts identiques, max sur S₅ V(s) ≥ max sur S₄R V(s). Le résultat réalisé peut néanmoins être inférieur si le choix s’appuie sur une estimation erronée ou si la validation et la consultation coûtent davantage. Une architecture additive doit conserver ses stratégies validées, estimer le bénéfice marginal des extensions et pouvoir les désactiver. La non-régression de la valeur nette n’est pas imposée par un accès à la vérité du test.

### 4.1. Critères communs et interprétation statistique

Soient V* la valeur de référence optimale, V̂ la valeur réelle de la solution proposée et Vmin la plus faible valeur admissible, calculées sur le modèle de vérité synthétique. Le regret R = V* − V̂ mesure la perte absolue. La fréquence exacte est la proportion de cas où R est inférieur à une tolérance numérique (10⁻⁹ ou 10⁻⁸ selon le programme). Lorsque V* est positif, la part de l’optimum V̂/V* est utile ; dans les bancs de méta-apprentissage, on utilise une qualité normalisée Q = 100[1 − R/(V* − Vmin)]. Un Q de 99 % n’est ni un taux de résolution exacte de 99 %, ni nécessairement une valeur économique égale à 99 % de V*. Les moyennes de ratios par monde peuvent différer du ratio des valeurs moyennes. Pour les jeux à états multiples, la référence dynamique maximise une valeur cumulée ou son espérance, et non nécessairement chaque réalisation.

Les unités statistiques sont les problèmes nouveaux et les mondes indépendants ; plusieurs points de mesure du même problème ne constituent pas plusieurs observations indépendantes. Les intervalles t sont calculés sur des écarts appariés, par monde lorsque le plan d’expérience le requiert. Les bancs exploratoires S1 à S11 initiaux n’appliquent pas de correction générale pour les comparaisons multiples. Les réplications et S12 (section 12) explicitent les échantillons indépendants, les quantiles et les fréquences de supériorité ; une correction de Bonferroni est appliquée aux cinq contrastes par régime de S12 et aux six conditions de l’agrégation de S11b répliquée. Elle ne couvre pas l’ensemble des comparaisons exploratoires. Les intervalles ne mesurent pas l’incertitude de la calibration, de la structure économique ni du passage au monde réel. Le recours à la vérité simulée est réservé à l’évaluation, sauf lorsque la référence est explicitement un oracle. Les écarts sont calculés avant arrondi.

### 4.2. Premiers contrôles : horizon de planification

Un premier environnement comporte deux stocks de capacités (infrastructures, compétences) et quatre actions (investir dans chaque stock, produire, épargner). Sur vingt ans, 30 entraînements de 600 exemples et 6 000 mondes de test comparent une règle prédéfinie, une sélection immédiate, une planification à trois ans, une planification à vingt ans et une acquisition active. Dans les conditions normales, les valeurs nettes synthétiques sont respectivement 38,31 ; 17,30 ; 25,24 ; 57,86 ; 61,37. Le gain de planification est réel dans ce modèle, mais les comparateurs ne représentent pas encore une addition stricte des capacités humaines et artificielles.

### 4.3. Mutualisation et contextualisation

Un deuxième environnement introduit 100 acteurs dans cinq secteurs, des capacités productives et des externalités. Les premiers comparateurs remplaçaient certaines règles humaines par une estimation statistique peu informée : les IA individuelles pouvaient alors faire moins bien que le conventionnel. Cette asymétrie motive une correction fondamentale : conserver les méthodes existantes, ajouter des propositions et évaluer leur intérêt. La mutualisation indifférenciée peut également produire un transfert négatif ; un modèle partagé complété par un ajustement individuel est testé.

Dans le banc d’essai additif, 100 mondes sont évalués sous quatre conditions (stabilité ou rupture, acteurs similaires ou différents). Chaque architecture conserve une proposition conventionnelle et les systèmes enrichis en ajoutent d’autres. Les activités composites sont toutefois réservées aux IA dans ce test, ce qui favorise leur potentiel. Le tableau présente des gains nets exploratoires ; le bilan économique final distinguera explicitement les gains bruts et les coûts.

*Tableau 7 — Gains nets simulés selon l’hétérogénéité et la rupture de contexte.*

| Environnement | IA individuelles / P0 | MTI partiel / P0 |
| --- | --- | --- |
| Hétérogénéité 0.2, stable | 6,4 % | 17,6 % |
| Hétérogénéité 0.2, rupture | 13,4 % | 38,1 % |
| Hétérogénéité 0.7, stable | 13,2 % | 23,2 % |
| Hétérogénéité 0.7, rupture | 22,1 % | 42,9 % |

Dans le test de contextualisation, l’ajout d’un ajustement individuel au modèle collectif améliore la valeur nette du système coordonné de 0,67 % en environnement homogène stable, de 3,49 % en environnement homogène perturbé, de 6,47 % en environnement hétérogène stable et de 13,87 % en environnement hétérogène perturbé. Ces écarts illustrent l’intérêt du compilateur de contextes dans le modèle choisi.

Un test suivant ouvre les 41 combinaisons de six ressources à tous les acteurs et apprend les transitions. La planification sur cinq ans par 48 trajectoires ne surpasse pas le comparateur mutualisé : l’erreur de modèle et l’absence de mémoire de stratégies limitent la recherche. Cela conduit à isoler le transfert d’apprentissage. En environnement stable et homogène, le comparateur mutualisé coordonné atteint 3 049,02 unités nettes contre 2 889,02 pour la planification apprise et 2 868,97 avec consultations expertes. Le moteur supplémentaire ne doit donc pas se substituer à une solution éprouvée sans validation indépendante.

### 4.4. Transfert de stratégies sur des problèmes inédits

Le banc de transfert comporte quatre décisions successives parmi quatre actions, soit 256 stratégies. Cent mondes par régime, vingt problèmes successifs et huit observations bruitées par problème permettent de comparer quatre méthodes à budget d’observation identique : T0 apprend localement ; T1 réutilise les connaissances ; T2 ajoute une mémoire de stratégies ; T3 ajuste le poids du transfert en fonction des erreurs observées. Les régimes sont transférable, peu transférable et rupture à mi-parcours. L’optimum exhaustif est réservé à l’évaluation.

![Figure 1](figures/figure-094-FR.png)

*Figure 1 — Regret moyen avant toute nouvelle observation, environnement transférable (100 mondes). Plus faible = meilleur.*

*Tableau 8 — Regret avant nouvelle observation dans le régime transférable.*

| Période | T0 local | T1 connaissances | T2 stratégies | T3 adaptatif |
| --- | --- | --- | --- | --- |
| 1–5 | 0,755 | 0,681 | 0,367 | 0,387 |
| 6–10 | 0,827 | 0,657 | 0,203 | 0,227 |
| 11–15 | 0,821 | 0,635 | 0,143 | 0,156 |
| 16–20 | 0,811 | 0,638 | 0,145 | 0,148 |

La mémoire des stratégies T2 réduit le regret initial de 0,367 à 0,145 entre les premières et dernières périodes. À la fin, le regret est 82,1 % inférieur à celui de T0 (0,811). Il s’agit d’une capacité réutilisable sur un nouveau problème, pas simplement de la mémorisation d’une réponse. La progression plafonne : le modèle ne démontre pas une croissance exponentielle.

### 4.5. Résistance au transfert négatif

*Tableau 9 — Regret moyen après huit observations.*

| Régime | T0 | T1 | T2 | T3 |
| --- | --- | --- | --- | --- |
| Transférable | 0,676 | 0,634 | 0,174 | 0,180 |
| Peu transférable | 0,883 | 0,978 | 0,664 | 0,557 |
| Rupture | 0,690 | 0,723 | 0,390 | 0,348 |

Après huit observations, T3 réduit le regret par rapport à T0 dans les trois régimes. T1 seul peut être contre-productif. Les séquences d’actions mémorisées ne sont toutefois pas des méthodes universelles de raisonnement ; les coûts informatiques complets ne sont pas égalisés.

### 4.6. Accélérer l’acquisition des capacités avant le déploiement

Le banc précédent limitait l’apprentissage à huit observations par problème. Pour dissocier le temps informatique du temps territorial, une nouvelle expérience conserve les 256 stratégies, mais entraîne un modèle de valeur à 24 paramètres sur des tirages répétés dans une banque de 1 024 contextes par monde. Vingt mondes indépendants sont étudiés, chacun avec 512 contextes de validation séparés et, pour la variante calibrée, 256 observations synthétiques de calibration. Les 20 millions de tirages virtuels ne sont donc pas 20 millions de situations réelles indépendantes.

*Tableau 10 — Effet de l’entraînement intensif sur la maîtrise des stratégies.*

| Tirages par monde | Fidèle : exact | Fidèle : proche | Biaisé : exact | Biaisé + calibration : exact |
| --- | --- | --- | --- | --- |
| 0 | 44,34 % | 49,70 % | 44,34 % | 75,68 % |
| 100 | 84,68 % | 92,24 % | 55,12 % | 79,92 % |
| 1 000 | 95,21 % | 99,50 % | 52,96 % | 79,72 % |
| 10 000 | 98,41 % | 100,00 % | 52,79 % | 79,05 % |
| 100 000 | 99,57 % | 100,00 % | 52,63 % | 79,16 % |
| 1 000 000 | 99,83 % | 100,00 % | 52,66 % | 79,09 % |

Sur 10 240 contextes de validation, la résolution exacte atteint 99,83 % après un million de tirages avec le modèle fidèle ; dès 10 000 tirages, toutes les solutions se situent à 0,1 unité ou moins de l’optimum. Le modèle biaisé plafonne à 52,66 % de solutions exactes ; la calibration partielle atteint 79,09 %. Ce résultat établit une possibilité de maîtrise rapide dans un modèle favorable, sans garantie universelle. Le seuil de quasi-optimalité diffère de celui retenu dans les bancs sectoriels (0,05).

### 4.7. Conséquences opérationnelles pour MTI

L’objectif du LTAA devient la production parallèle de capacités validées, plutôt que leur acquisition au rythme des années territoriales. Le modèle du monde peut être amélioré avec le MIN et les données locales ; l’apprentissage intensif permet ensuite d’explorer rapidement des stratégies. Une politique maîtrisée doit pouvoir être réutilisée à faible coût, surveillée et, si nécessaire, réentraînée. Le temps de calcul observé dans ce modèle réduit n’est pas une estimation du temps d’apprentissage d’un réseau hydraulique ou d’un système électrique réel.

## 5. Trois applications sectorielles à la Martinique

Le passage du banc abstrait à une application territoriale exige des données, des lois physiques et des critères de service. Les exemples ci-dessous orientent trois pilotes ; les résultats numériques ultérieurs proviennent de modèles stylisés et non de données de réseau ou d’entreprises.

### 5.1. Eau : apprendre à programmer les interventions

La Direction de l’environnement, de l’aménagement et du logement (DEAL) indiquait en octobre 2023 un rendement des réseaux évalué à 53 % [8]. Les indicateurs du Système d’information sur les services publics d’eau et d’assainissement (SISPEA) permettent une observation par service et par année [9]. Un moteur spécialisé pourrait apprendre à sélectionner et ordonner recherche de fuites, sectorisation, régulation de pression, renouvellement, stockage et maintenance. EPANET [10] offre un environnement physique pour simuler débits, pressions et qualité de l’eau. Les données nécessaires comprennent la topologie des réseaux, les mesures de pression et de débit, les casses, la demande et les coûts. Un premier pilote en mode conseil, sur un secteur instrumenté, comparerait les recommandations aux pratiques de l’exploitant ; la qualité sanitaire et la pression minimale resteraient des contraintes impératives. Notre banc d’essai ne simule pas de réseau hydraulique réel.

### 5.2. Énergie : apprendre à piloter un système insulaire

Électricité de France (EDF) indiquait en mars 2024 que les renouvelables représentaient 26 % du mix électrique de 2023 [11]. Dans un système insulaire, les besoins de stockage, de flexibilité et de sûreté doivent être étudiés ensemble. Un environnement d’apprentissage pourrait associer photovoltaïque, stockage, effacement, efficacité, réseau et capacité pilotable. CityLearn [12] fournit un exemple de banc d’essai pour la gestion énergétique, sans constituer un modèle de la Martinique. Les profils horaires, coûts, contraintes de fréquence et de réserve, disponibilités et scénarios météorologiques seraient indispensables. Un pilote comparerait des politiques de gestion énergétique sous plusieurs semaines de conditions inédites, avec contraintes de sûreté et supervision humaine. Notre modèle réduit ne représente ni flux électriques ni fréquence.

### 5.3. Logistique alimentaire : découvrir des combinaisons

En 2022, l’Institut national de la statistique et des études économiques (Insee) a mesuré des prix alimentaires supérieurs de 40 % à ceux de la France métropolitaine [13]. Le protocole public de lutte contre la vie chère décrit notamment des contraintes d’éloignement et d’échelle [14]. MTI pourrait explorer consolidation des commandes, transport, stocks, chaîne du froid, approvisionnement local et mutualisation logistique. Les données nécessaires comprennent volumes, délais, coûts rendus, ruptures, pertes et conditions contractuelles. Le modèle devrait distinguer économies de coûts et répercussion effective sur les prix aux consommateurs, en tenant compte de la concurrence. Un pilote de consolidation volontaire auprès de quelques acteurs mesurerait coûts et taux de service, sans échange anticoncurrentiel de données sensibles. Notre score synthétique ne prédit aucune baisse de prix.

Dans chacun des domaines, les connaissances, modèles et stratégies validés pourraient être mis à disposition des acteurs. Les résultats d’un pilote ne doivent pas être transférés à un autre site sans examen des conditions de transportabilité.

### 5.4. Méthode d’entraînement des moteurs sectoriels

Le programme Python joint utilise NumPy et une graine maîtresse 20261129. Chaque domaine contient vingt mondes paramétriques indépendants. Un portefeuille binaire peut retenir au maximum trois interventions parmi six, soit 42 possibilités (y compris l’inaction). Trois variables de contexte synthétiques décrivent tension, capacité locale et demande. Le modèle de valeur est un score sans dimension : V(a,x)=3 + φ(a,x)·(β+θ), où φ comprend six variables d’action, quinze interactions par paires et dix-huit interactions action-contexte. β est un a priori commun fixé par domaine et θ une perturbation locale aléatoire normale d’écart-type 0,20. Les paramètres et tous les coûts sont fictifs.

Dans chaque monde, on estime les 39 coefficients inconnus par régression ridge à partir de portefeuilles tirés aléatoirement et d’observations bruitées (écart-type 0,15). Les volumes cumulatifs sont 0, 100, 1 000, 10 000 et 100 000 expériences. Le choix final maximise le score appris sur les 42 portefeuilles. Ce dispositif constitue une forme d’apprentissage supervisé de la valeur par simulation, proche d’un problème de bandit contextuel ; ce n’est ni un autojeu compétitif ni une politique neuronale séquentielle de type AlphaZero.

Trois variantes sont évaluées : modèle fidèle ; modèle biaisé par une perturbation systématique supplémentaire (écart-type 0,16, 0,23 ou 0,34 selon le domaine) ; modèle biaisé recalibré par 256 observations synthétiques indépendantes, avec une pénalité de proximité de 12. Les différences de biais sont des choix exploratoires, non des mesures sectorielles. Chaque monde possède 256 contextes de test séparés de l’entraînement et de la calibration. Les 60 mondes représentent six millions d’expériences virtuelles de base et 15 360 contextes de validation. L’optimum exhaustif est connu uniquement pour l’évaluation.

### 5.5. Indicateurs et test de maîtrise

Le regret est la différence entre le score optimal exhaustif et le score retenu. On mesure le taux exact (regret inférieur à 10⁻⁹), le taux proche de l’optimum (regret inférieur ou égal à 0,05), et le regret moyen. Les résultats sont moyennés par monde. Un test de transfert intersectoriel véritable n’est pas réalisé dans ces bancs sectoriels : les secteurs partagent la forme mathématique, mais apprennent séparément.

### 5.6. Résultats : acquisition accélérée des capacités

![Figure 2](figures/figure-123-FR.png)

*Figure 2 — Taux de résolution exactement optimale selon le nombre d’expériences virtuelles, modèle fidèle.*

Après 10 000 expériences, les 15 360 contextes de test sont résolus à moins de 0,05 unité de l’optimum ou à ce seuil. Après 100 000, le taux exact atteint 99,20 % dans l’eau, 99,14 % dans l’énergie et 99,32 % dans la logistique. La convergence est facilitée par la correspondance entre la famille mathématique du modèle et celle de la vérité synthétique. Le temps cumulé moyen des opérations d’entraînement mesurées est de l’ordre de 0,05 à 0,09 seconde par monde à 100 000 observations ; ces timings excluent la construction du modèle, la calibration et la validation et ne sont pas extrapolables à un jumeau numérique réel.

![Figure 3](figures/figure-126-FR.png)

*Figure 3 — Comparaison de la fidélité, du biais et de la calibration du modèle, à 100 000 expériences.*

La calibration améliore le modèle biaisé, mais n’atteint pas la maîtrise du modèle fidèle. Dans les trois secteurs, la calibration seule à budget virtuel nul est même meilleure que la calibration après entraînement intensif biaisé : l’a priori issu du simulateur contaminé reste trop influent. Ce résultat suggère de tester un mécanisme de rejet du modèle et de sélection de la source d’information, plutôt que d’augmenter systématiquement le calcul.

*Tableau 11 — Taux de résolution exactement optimale après 100 000 expériences virtuelles par monde.*

| Domaine | Modèle fidèle | Modèle biaisé | Biaisé, recalibré |
| --- | --- | --- | --- |
| Eau | 99,20 % | 41,58 % | 71,99 % |
| Énergie | 99,14 % | 26,31 % | 59,43 % |
| Logistique | 99,32 % | 29,20 % | 58,85 % |

La maîtrise d’un jeu est un actif : elle peut être acquise une fois, puis mobilisée sur de nombreux problèmes de même famille. Six effets économiques sont à distinguer : optimalité des solutions, rapidité de résolution, études et expérimentations évitées, diffusion collective de la capacité, combinaison avec d’autres jeux et valorisation extérieure. Ces effets sont conditionnés par la qualité du modèle et la répétabilité des problèmes ; leur valorisation requiert des coûts mesurés et une référence professionnelle.

## 6. Économie des décisions répétées à espace de choix fixe

Cent acteurs (34 eau, 33 énergie, 33 logistique) traitent un contexte annuel pendant vingt ans. Une hausse synthétique de la tension intervient à l’année 11 ; elle ne représente pas une crise calibrée. Les observations communes d’apprentissage sont identiques entre scénarios, et le contexte n’est pas modifié par les décisions. Ce rejeu mesure une valeur décisionnelle répétée, non une trajectoire macroéconomique endogène.

Dans le rejeu, P0 sélectionne un portefeuille à partir de l’a priori commun, P1 ajoute une estimation individuelle, P3C ajoute un modèle sectoriel mutualisé, P4 ajoute une proposition issue du simulateur biaisé entraîné et P5 ajoute une proposition recalibrée et actualisée. Toutes les propositions précédentes restent disponibles. Les variantes sont des approximations : P3C ne réalise pas une coordination endogène des investissements ; P5 ne représente ni un MIN réel, ni un LTAA complet. Une évaluation bruitée indépendante (écart-type 0,12) sélectionne parmi les propositions, sans accès à leur score exact. Les observations annuelles communes sont des mesures synthétiques sur des portefeuilles tirés aléatoirement, et non les conséquences des choix adoptés.

Les systèmes P0, P1, P3C, P4 et P5 correspondent respectivement à la référence conventionnelle, aux IA individuelles, à la mutualisation sectorielle, à l’ajout d’un moteur intensivement entraîné et à son ajout avec calibration. La dénomination MTI partiel désigne uniquement les fonctions effectivement représentées ; P5 ne constitue pas le MTI complet.

### 6.1. Résultats économiques bruts : progression et cumul

Les bénéfices sont d’abord examinés sans déduire les coûts spécifiques des architectures. Ils correspondent à des scores décisionnels synthétiques, et non à des euros ou au produit intérieur brut. Le calcul est apparié sur vingt groupes de trois mondes ; les cent acteurs traitent chacun un problème par an.

![Figure 4](figures/figure-137-FR.png)

*Figure 4 — Gain brut de chaque architecture par rapport à P0, par période de cinq ans. Le dénominateur est la valeur brute de P0 de la période.*

*Tableau 12 — Valeur conventionnelle et gains bruts par période de cinq ans.*

| Période | P0 brut | P1 gain | P3C gain | P4 gain | P5 gain |
| --- | --- | --- | --- | --- | --- |
| 1–5 | 1 990,6 | 50,6 | 200,2 | 240,1 | 261,8 |
| 6–10 | 1 988,2 | 112,8 | 267,8 | 266,7 | 267,8 |
| 11–15 | 2 241,7 | 124,4 | 238,4 | 236,8 | 237,1 |
| 16–20 | 2 247,7 | 144,4 | 234,7 | 233,1 | 233,3 |

Les gains bruts de P1 et P3C augmentent entre les premières et dernières périodes. Pour P5, le gain brut de la première période atteint 261,8 unités, contre 200,2 pour P3C. L’avance marginale de l’entraînement initial est donc concentrée au démarrage : P3C accumule ensuite suffisamment d’observations pour rattraper P5. Il serait erroné de présenter cette expérience comme une preuve d’une divergence économique durable due au Game Learning.

### 6.2. Gains bruts cumulés à 5, 10, 15 et 20 ans

*Tableau 13 — Gains bruts cumulés sur P0.*

| Horizon | P1 | P3C | P4 | P5 |
| --- | --- | --- | --- | --- |
| 5 ans | 50,6 | 200,2 | 240,1 | 261,8 |
| 10 ans | 163,4 | 468,1 | 506,8 | 529,7 |
| 15 ans | 287,7 | 706,5 | 743,5 | 766,7 |
| 20 ans | 432,1 | 941,1 | 976,6 | 1 000,1 |

### 6.3. Valeur brute totale et gains relatifs

*Tableau 14 — Valeur brute totale et comparaison avec P0.*

| Architecture | Valeur brute | Gain brut sur P0 | Gain (%) |
| --- | --- | --- | --- |
| P0 | 8 468,2 | 0,0 | 0,00 % |
| P1 | 8 900,3 | 432,1 | 5,10 % |
| P3C | 9 409,3 | 941,1 | 11,11 % |
| P4 | 9 444,8 | 976,6 | 11,53 % |
| P5 | 9 468,3 | 1 000,1 | 11,81 % |

Ces premiers bancs montrent des mécanismes distincts, qui ne sont pas tous intégrés au rejeu. Le transfert intersectoriel et la réallocation des moyens d’apprentissage sont donc étudiés dans une deuxième expérience économique à graphe de capacités (sections 14–18).

Le rejeu à choix fixes ne permet pas de trancher la question centrale. P5 présente un avantage brut cumulé de 61,6 unités sur P3C à cinq ans, puis de 59,0 à vingt ans. Ce plafonnement est compatible avec un système dont la connaissance des problèmes existants finit par converger. Il ne réfute pas, à lui seul, l’hypothèse d’une production cumulative de capacités. Il oblige à la tester dans un environnement où les catégories de problèmes, les méthodes et les possibilités d’action se renouvellent.

### 6.4. Estimation des coûts et premier bilan net

Les coûts du rejeu sont des hypothèses expérimentales. Les forfaits annuels par acteur sont 0 ; 0,015 ; 0,025 ; 0,035 ; 0,045 unité pour P0 à P5. Chaque proposition supplémentaire distincte coûte 0,05 unité. La référence P0 a zéro coût supplémentaire, non zéro coût de fonctionnement réel. Les dépenses de construction et maintenance du modèle, d’entraînement, de calibration, du MIN et de gouvernance ne font pas l’objet d’un chiffrage séparé. Il serait trompeur de convertir ces montants synthétiques en euros.

Le tableau rassemble les résultats de la même expérience économique. Les coûts sont des estimations synthétiques issues des forfaits et du nombre de propositions évaluées, et non un budget du MTI réel. Les gains bruts et nets sont calculés relativement à P0.

*Tableau 15 — Gains et coûts supplémentaires à vingt ans, espace fixe.*

| Système | Gain brut | Forfait | Tests | Coût total | Gain net | Gain net % |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | 0,0 | 0,0 | 0,0 | 0,0 | 0,0 | 0,00 % |
| P1 | 432,1 | 30,0 | 54,2 | 84,2 | 347,9 | 4,11 % |
| P3C | 941,1 | 50,0 | 117,3 | 167,3 | 773,8 | 9,14 % |
| P4 | 976,6 | 70,0 | 176,8 | 246,8 | 729,8 | 8,62 % |
| P5 | 1 000,1 | 90,0 | 190,9 | 280,9 | 719,2 | 8,49 % |

P5 produit 1 000,1 unités supplémentaires brutes par rapport à P0 ; après 280,9 unités de coûts, le gain net est de 719,2. P3C obtient un gain net de 773,8. Le coût marginal P5−P3C (113,54) excède le gain brut marginal (58,94). À performances brutes inchangées, le coût total de P5 doit être inférieur à 226,3 unités pour dépasser P3C, soit une réduction de 19,4 % (ou environ 48 % du coût marginal). L’intervalle de confiance exploratoire à 95 % de l’écart net P5−P3C est [−68,62 ; −40,59] ; il ne couvre pas l’incertitude structurelle du modèle.

![Figure 5](figures/figure-152-FR.png)

*Figure 5 — Décomposition des gains et coûts cumulés sur vingt ans.*

### 6.5. Trois dénominateurs, trois lectures des gains

Soit V₀ la valeur totale du système conventionnel (8 468,19 unités), Vᵢ la valeur brute de l’architecture i et Cᵢ son coût supplémentaire. Le gain brut Gᵢ = Vᵢ − V₀ ; le gain net Nᵢ = Gᵢ − Cᵢ. La hausse de valeur totale nette sur P0 est 100 × Nᵢ / V₀. Pour comparer les suppléments de valeur dus aux architectures, on calcule 100 × (Gᵢ / G₁ − 1) avant coûts, et 100 × (Nᵢ / N₁ − 1) après coûts. Ces derniers ratios ne sont pas des taux de croissance de la production totale.

Pour P5 : (9 187,4 − 8 468,2) / 8 468,2 = 8,49 % ; (1 000,1 − 432,1) / 432,1 = 131,4 % ; (719,2 − 347,9) / 347,9 = 106,7 %. P5 produit donc environ 2,07 fois le supplément net de P1. En revanche, la valeur totale nette de P5 excède celle de P1 de 4,21 %. Le supplément de P0 est nul : aucun ratio de supplément sur P0 ne peut être calculé.

*Tableau 16 — Comparaison des suppléments de valeur selon les dénominateurs.*

| Système | Valeur nette totale / P0 | Supplément brut / P1 | Supplément net / P1 |
| --- | --- | --- | --- |
| P1 | 4,11 % | 0,0 % | 0,0 % |
| P3C | 9,14 % | 117,8 % | 122,4 % |
| P4 | 8,62 % | 126,0 % | 109,8 % |
| P5 | 8,49 % | 131,4 % | 106,7 % |

![Figure 6](figures/figure-158-FR.png)

*Figure 6 — Indices des suppléments de valeur sur P0, avant et après coûts ; P1 = 100 pour chaque série.*

La comparaison des suppléments est utile pour isoler l’apport relatif de l’organisation, mais sa taille dépend du supplément de référence de P1. Elle doit toujours être publiée avec les montants absolus et le gain relatif à la valeur totale.

### 6.6. L’apprentissage comme investissement et économie de ressources

Le Livre blanc [15, chap. 7–8, 14] pose déjà le principe du rendement d’apprentissage et de la capacité résiduelle. Une capacité acquise est un investissement : elle exige un coût de construction, d’entraînement, de validation, de documentation et de maintenance. Mais elle peut éviter des études répétées, des consultations, du calcul et des essais, ou raccourcir leur durée. La valeur de meilleure décision et les économies de ressources sont deux effets distincts. Un même gain ne doit pas être compté deux fois.

### 6.6.1. Économie d’observations à qualité comparable

*Tableau 17 — Budget de transfert permettant d’égaler le regret local après huit observations.*

| Régime | T0 : regret après 8 | T3 : observations | T3 : regret | Observations évitables |
| --- | --- | --- | --- | --- |
| Transférable | 0,676 | 0 | 0,230 | 8 |
| Peu transférable | 0,883 | 2 | 0,840 | 6 |
| Rupture | 0,690 | 0 | 0,522 | 8 |

Les chiffres sont recalculés à partir des 96 000 relevés du banc de transfert (100 mondes par régime, 20 problèmes, quatre architectures et quatre checkpoints). Le seuil de qualité est le regret moyen de T0 après huit observations ; on retient le premier checkpoint de T3 dont la moyenne est au moins aussi bonne. Dans le régime transférable, T2 obtient également 0,215 sans observation contre 0,676 pour T0 après huit. Ce résultat suggère une économie potentielle de huit observations par nouveau problème. Il ne prouve pas qu’un arrêt individuel est sûr : le seuil repose sur des moyennes de test, non sur un mécanisme d’arrêt opérationnel.

À coût unitaire c d’une observation, l’économie brute potentielle est (8 − n) × c par problème. Pour 100 problèmes de même famille, avec c = 0,05 unité à titre illustratif, huit observations évitables représentent 40 unités ; quatre en représentent 20 ; deux en représentent 10. Ce calcul est indépendant du rejeu économique : aucune de ces sommes n’est directement ajoutée à ses gains.

### 6.6.2. Coûts complets et réutilisation

Pour une capacité validée et N usages comparables, l’économie nette est E = N × (c₀ − cᵣ) − A − M, où c₀ est le coût d’une résolution sans réutilisation, cᵣ le coût résiduel de réutilisation et de contrôle, A le coût initial supplémentaire d’acquisition et M la maintenance cumulée. Le seuil de rentabilité est N > (A + M)/(c₀ − cᵣ), si c₀ > cᵣ. La formule suppose une qualité comparable. Les économies de temps ne deviennent des économies financières que si les ressources sont réellement libérées ou réaffectées à une activité valorisée.

Exemple sectoriel : dans l’eau, réutiliser un modèle de priorisation peut éviter de reconstruire une étude ; dans l’énergie, une politique validée peut limiter les nouvelles recherches de réglage ; en logistique, des modèles de stock et de mutualisation peuvent être repris. Les contrôles de sécurité, la calibration locale et la protection des données restent nécessaires. Le mode miroir du LTAA doit mesurer ces coûts et la qualité avant généralisation.

### 6.7. Application comptable au rejeu de vingt ans

Les fichiers du rejeu contiennent le nombre de propositions supplémentaires évaluées par année, monde et architecture. Chaque évaluation coûte 0,05 unité. Nous construisons un scénario explicite de réutilisation : une part rᵢ des évaluations peut être remplacée par une vérification moins coûteuse, à qualité et décisions inchangées. Le taux croît linéairement de la première à la cinquième année, puis reste stable : rᵢ(t) = rᵢ × min(t/5, 1). La vérification résiduelle coûte 20 % du test complet. Les valeurs sont des hypothèses illustratives, non des taux mesurés. P1 et P3C bénéficient aussi de réutilisation ; P0 conserve ses pratiques existantes, dont le coût commun n’est pas observé dans le fichier.

*Tableau 18 — Hypothèses comptables de réutilisation, espace fixe.*

| Système | Tests sur 20 ans (moy.) | Taux final rᵢ | Acquisition A | Maintenance annuelle |
| --- | --- | --- | --- | --- |
| P0 | 0,0 | 0 % | 0,0 | 0,0 |
| P1 | 1 083,7 | 10 % | 2,0 | 0,1 |
| P3C | 2 346,5 | 25 % | 6,0 | 0,3 |
| P4 | 3 536,4 | 50 % | 12,0 | 0,5 |
| P5 | 3 817,3 | 65 % | 16,0 | 0,7 |

On conserve les forfaits existants et l’intégralité des gains bruts. Seuls les coûts des évaluations supplémentaires sont réduits ; les coûts d’acquisition et maintenance ajoutés ici représentent un surcoût résiduel du dispositif de réutilisation, non couvert par les forfaits existants. Cette convention prudente doit être vérifiée par une comptabilité réelle. L’économie brute Sᵢ = Σₜ 0,05 × testsᵢ(t) × rᵢ(t) × 0,8 ; l’économie nette Eᵢ = Sᵢ − Aᵢ − 20mᵢ. Les sommes sont non actualisées, dans les mêmes unités synthétiques.

*Tableau 19 — Économies et coûts révisés, scénario comptable.*

| Système | Économie brute | Acquisition + maintenance | Économie nette | Coût révisé |
| --- | --- | --- | --- | --- |
| P0 | 0,0 | 0,0 | 0,0 | 0,0 |
| P1 | 4,2 | 4,0 | 0,2 | 84,0 |
| P3C | 22,2 | 12,0 | 10,2 | 157,1 |
| P4 | 65,1 | 22,0 | 43,1 | 203,7 |
| P5 | 90,2 | 30,0 | 60,2 | 220,7 |

Les économies sont limitées aux évaluations effectivement comptabilisées. Aucun gain de production additionnel, économie d’étude externe ou revenu d’exportation n’est imputé. Les coûts conventionnels communs ne sont pas retranchés ; la comparaison ne mesure donc pas l’ensemble du potentiel d’économies de MTI. Le maintien de la valeur brute après substitution des tests est une hypothèse conditionnelle qui devra être testée par un nouvel algorithme de décision et une validation indépendante.

### 6.8. Sensibilité et conditions de rentabilité

Avant réutilisation, P5 est en retrait de 54,6 unités nettes sur P3C. Pour inverser ce classement, son économie nette doit dépasser celle de P3C de 54,6 unités. Avec les hypothèses ci-dessus pour P3C et les coûts résiduels de P5, le taux final de réutilisation de P5 doit dépasser 68,3 % de l’ensemble des évaluations supplémentaires selon la convention de calcul. Cette condition n’est pas une estimation du taux atteignable.

*Tableau 20 — Sensibilité du gain net aux taux de réemploi.*

| Hypothèse | P1 net | P3C net | P4 net | P5 net |
| --- | --- | --- | --- | --- |
| Aucune réutilisation | 343,9 | 761,8 | 707,8 | 689,2 |
| Moitié des taux | 346,0 | 772,9 | 740,4 | 734,3 |
| Scénario central | 348,1 | 784,0 | 773,0 | 779,4 |
| Taux majorés de 50 % (plafond 100 %) | 350,2 | 795,1 | 805,5 | 824,5 |

Dans la première ligne, les coûts résiduels sont engagés mais aucune réutilisation ne se réalise ; le rejeu sans dispositif additionnel reste la référence du premier bilan net (section 6.4). Les scénarios partagent les mêmes gains bruts et les mêmes coûts fixes. La sensibilité montre qu’une économie d’apprentissage ne doit pas être assimilée à un bénéfice certain. Une validation en mode miroir mesurera les taux de réemploi admissibles, les coûts de contrôle, les pertes de qualité et les coûts de maintenance.

### 6.9. Bilan du scénario comptable de réutilisation

*Tableau 21 — Bilan du scénario comptable de réutilisation.*

| Système | Gain brut | Coûts initiaux | Économie brute | Nouveaux coûts | Gain net révisé |
| --- | --- | --- | --- | --- | --- |
| P0 | 0,0 | 0,0 | 0,0 | 0,0 | 0,0 |
| P1 | 432,1 | 84,2 | 4,2 | 4,0 | 348,1 |
| P3C | 941,1 | 167,3 | 22,2 | 12,0 | 784,0 |
| P4 | 976,6 | 246,8 | 65,1 | 22,0 | 773,0 |
| P5 | 1 000,1 | 280,9 | 90,2 | 30,0 | 779,4 |

Le gain net révisé est le gain brut moins les coûts du rejeu, plus l’économie brute d’évaluations, moins les nouveaux coûts d’acquisition et de maintenance. Les économies sont donc visibles séparément des gains de production.

![Figure 7](figures/figure-183-FR.png)

*Figure 7 — Effet comptable des économies d’apprentissage, à valeur brute inchangée. Hypothèses non calibrées.*

Dans ce premier scénario comptable, P5 obtient 779,4 unités de gain net, soit 9,20 % de valeur totale supplémentaire sur P0 et 123,9 % de supplément net par rapport à P1. P3C conserve un léger avantage net. Le résultat motive la construction d’un environnement à capacités cumulatives, sans préjuger des coûts ou bénéfices réels en euros.

Ce résultat met en évidence une limite de l’espace fixe. Avec les mêmes 42 portefeuilles et une alimentation commune des modèles par des observations exogènes, le comparateur mutualisé peut rattraper une grande partie de l’avantage initial. Les performances ne mesurent pas encore une extension du champ des problèmes accessibles. Une architecture territoriale apprenante doit pouvoir acquérir des capacités nouvelles, avec des effets sur les choix futurs.

## 7. Production cumulative de capacités : un graphe de prérequis

Deux expériences ont été exécutées sur des territoires synthétiques de 100 demandes par an pendant vingt ans, réparties entre trois secteurs stylisés. On compare un graphe de 60 familles, susceptible de saturation, à un graphe de 360 familles. Chaque monde possède ses propres paramètres, valeurs et demandes ; à l’intérieur d’un régime les mêmes mondes et demandes exogènes sont utilisés pour toutes les architectures. Les deux graphes ne diffèrent pas seulement par la taille : le second emploie une régression contextuelle sectorielle plus exigeante, un contrôle de réutilisation bruité, une validation à quatre observations et une réorientation adaptative du transfert. Il s’agit donc de deux bancs complémentaires, non d’une ablation isolant exclusivement le nombre de familles.

### 7.1. Le graphe et les choix

Dans le graphe élargi, 72 familles sont ouvertes au départ ; quatre vagues supplémentaires apparaissent tous les trois ans. Chaque famille avancée exige deux capacités du niveau précédent : l’une dans le même secteur, l’autre dans un autre secteur. Les familles et leurs caractéristiques potentielles sont communes à tous. Les huit stratégies par famille comprennent une option de référence de gain incrémental nul. Les stratégies sont décrites par six caractéristiques, dont une constante ; les caractéristiques des familles dérivées héritent en partie des caractéristiques des deux parents. L’avantage n’est pas inscrit dans la valeur des stratégies de P5 : les paramètres économiques et les erreurs sont communs aux architectures.

La valeur réelle d’une stratégie synthétique est une fonction linéaire de caractéristiques, de coefficients communs et sectoriels, et d’une composante résiduelle. Les coefficients sont tirés aléatoirement. Le modèle virtuel utilise des coefficients biaisés et une composante propre ; les systèmes ne peuvent accéder à la valeur réelle qu’à travers une observation bruitée lors d’un test ou d’un contrôle. Le dispositif d’évaluation calcule les gains et le regret à partir des valeurs latentes. Si les prérequis manquent, la demande reste sans intervention supplémentaire, mais la solution conventionnelle de gain incrémental nul reste accessible. Cette hypothèse de prérequis stricts représente un cas de dépendance forte et peut amplifier les écarts entre organisations.

### 7.2. Architectures comparées

*Tableau 22 — Définition opérationnelle des architectures dans le graphe de capacités.*

| Architecture | Mécanismes représentés |
| --- | --- |
| P0 | Dix communautés de dix acteurs ; mémoire et régression sectorielle locales ; recherche de base. |
| P1 | P0 + priorités estimées à partir de simulations simples (8 observations virtuelles par stratégie, sous forme analytique). |
| P3C | Mémoire et régression sectorielles mutualisées entre tous les acteurs, recherche de base. |
| P4 | P3C + modèle virtuel (64 observations virtuelles par stratégie, sous forme analytique) et correction sectorielle par observations. |
| P4 renforcé | P4 + même règle de ciblage des prérequis et de réinvestissement que P5. |
| P5 | P4 renforcé + transfert intersectoriel adaptatif et une micro-mission d’expertise annuelle. |
| Ablations | P5 sans MIN, sans transfert intersectoriel, sans réinvestissement, sans ciblage des recherches. |

Les observations virtuelles sont représentées par une moyenne gaussienne dont la dispersion décroît comme l’inverse de la racine du nombre d’observations ; il ne s’agit pas de l’entraînement chronométré d’un réseau neuronal. Les modèles statistiques sont ajustés séquentiellement à partir des observations. Pour P5, le poids relatif d’un modèle mutualisé entre secteurs est révisé en comparant ses erreurs de prédiction aux erreurs du modèle sectoriel sur les observations successives. Le MIN fournit une estimation bruitée d’un coefficient de correction du modèle virtuel ; cette expertise n’est pas comptée comme une validation opérationnelle.

Toutes les architectures disposent d’un budget de base de 25 tests de recherche par an en plus des demandes. Le ciblage simple privilégie la demande observée et la proximité de validation. Le ciblage avancé ajoute le nombre de descendants de la famille candidate. Le réinvestissement alloue 15 % de la valeur nette positive de l’année précédente à des tests supplémentaires, plafonnés à 30 tests par an (la règle réserve 0,18 unité par test). Les tests réellement réalisés sont facturés. Les ressources de P4 renforcé et P5 suivent la même règle, mais ne sont pas exactement identiques car les résultats antérieurs diffèrent. L’ablation sans réinvestissement conserve le budget de base.

### 7.3. Validation, réutilisation et obsolescence

Une capacité satisfait le critère de validation lorsque la stratégie estimée la meilleure a fait l’objet d’au moins quatre observations locales et que leur moyenne excède 0,25 unité. Elle est alors réutilisable avec un contrôle moins coûteux mais plus bruité. Un résultat moyen devenu trop faible peut déclencher son retrait. Dans le régime de rupture, à la onzième année, les mécanismes de certains secteurs et niveaux évoluent ; une alerte commune invalide les familles affectées et déclenche leur réévaluation. Les capacités ne sont pas garanties optimales : un critère de validation positif n’est pas une preuve d’optimalité, et la qualité est également mesurée par le regret et le taux de proximité de l’optimum.

*Tableau 23 — Hypothèses de coûts dans le graphe élargi.*

| Charge | Hypothèse synthétique |
| --- | --- |
| Test complet | 0,15 unité par observation ; même coût pour tous. |
| Contrôle d’une réutilisation | 0,03 unité (20 % du test complet), avec bruit accru. |
| Simulation virtuelle | 0,02 + 0,0008 × nombre d’observations par stratégie, facturé à l’ouverture de la famille. |
| Mission d’expertise | 0,25 unité par année et territoire, pour les variantes concernées. |
| Validation et documentation | 0,08 unité par événement de validation. |
| Maintenance | 0,008 unité par famille disponible et par an, par mémoire. |
| Mutualisation / coordination | 0,65 unité par an pour les architectures mutualisées. |

Ces coûts sont estimés par convention dans une unité synthétique ; ils n’ont aucune équivalence déterminée en euros. Les coûts de fonctionnement conventionnels communs et la valeur de l’activité conventionnelle hors interventions étudiées ne sont pas représentés. Toutes les valeurs publiées sont non actualisées. Aucun revenu d’exportation ni effet multiplicateur macroéconomique n’est ajouté.

### 7.4. Régimes, unités statistiques et reproductibilité

Le graphe de 60 familles est testé sur trois régimes (central, faible transfert, modèle fortement biaisé), 40 mondes et neuf architectures, soit 1 080 trajectoires et 21 600 relevés annuels. Le graphe de 360 familles est testé sur quatre régimes (central, modèle fidèle, faible transfert et rupture), 40 mondes et dix architectures, soit 1 600 trajectoires et 32 000 relevés annuels. Les expériences utilisent des mondes appariés par architecture, et les régimes partagent en partie les tirages : ils ne constituent pas autant d’échantillons indépendants supplémentaires. Les intervalles à 95 % sont calculés sur les différences appariées des 40 mondes dans chaque régime, par l’intervalle t de Student. Ils sont exploratoires, non corrigés pour les comparaisons multiples, et ne couvrent pas les incertitudes de structure ou de calibration.

### 7.5. Résultats : divergence des capacités et des performances

![Figure 8](figures/figure-203-FR.png)

*Figure 8 — Stock moyen de capacités validées : banc à faible nombre de familles et banc élargi. Régime central, 40 mondes par banc. Les paramètres des deux bancs diffèrent également sur d’autres dimensions.*

Dans le graphe de 60 familles, P3C, P4 et P5 atteignent respectivement 59,6, 59,6 et 59,5 familles à vingt ans : leur patrimoine disponible est presque saturé. Dans le graphe élargi, l’écart entre P5 et P3C croît au cours du temps. Un ensemble de familles potentielles reste non validé à vingt ans, dont certaines ne sont pas encore accessibles faute de prérequis. L’expérience établit une divergence dans le second dispositif, et illustre la nécessité d’éviter un banc d’essai où l’objet de l’apprentissage s’épuise trop vite.

*Tableau 24 — Patrimoine moyen de capacités validées, graphe de 360 familles.*

| Année | P3C | P4 | P4 renforcé | P5 | P5 / P3C |
| --- | --- | --- | --- | --- | --- |
| 5 | 74,2 | 77,1 | 102,0 | 101,8 | +37,2 % |
| 10 | 124,9 | 128,3 | 180,4 | 179,3 | +43,6 % |
| 15 | 165,4 | 168,2 | 246,9 | 242,9 | +46,9 % |
| 20 | 201,1 | 201,5 | 308,5 | 303,7 | +51,0 % |

À vingt ans, P5 dispose d’environ 304 familles validées contre 201 pour P3C et P4, mais P4 renforcé en dispose d’environ 309. Ainsi, l’écart de 51 % sur le patrimoine P5/P3C résulte surtout du ciblage de l’apprentissage et du réinvestissement. Une validation est ici un événement répondant au seuil statistique défini par le programme, non l’équivalent d’une compétence professionnelle certifiée.

![Figure 9](figures/figure-208-FR.png)

*Figure 9 — Les quatre indicateurs du capital cognitif dans le régime central. La productivité est le rapport entre le nombre de validations (y compris les revalidations) et les coûts directs de tests, simulation, expertise et validation. Les valeurs nettes et la productivité sont moyennées sur cinq ans.*

Le niveau de complexité par demande passe, en dernière année, de 0,77 pour P3C à 1,72 pour P5. Sur vingt ans, P3C traite 1 403,8 demandes sur 2 000, P4 1 419,8 et P5 1 796,9 ; P4 renforcé en traite 1 806,3. L’avantage économique ne découle donc pas seulement du meilleur choix parmi les stratégies existantes, mais d’une augmentation de la couverture de problèmes accessibles. Les demandes non traitées conservent leur solution conventionnelle, dont la valeur commune n’est pas comptée.

L’hypothèse d’une productivité croissante de l’apprentissage n’est en revanche pas confirmée. Pour P5, le ratio des validations aux dépenses directes vaut environ 1,01, 1,03, 0,96 et 0,99 au cours des quatre périodes de cinq ans. Il est inférieur à celui de P3C à partir de la deuxième période. Une part importante de l’augmentation du patrimoine provient donc du volume de recherche financé, et non d’une amélioration démontrée du nombre de capacités produites par unité de coût. La complexité plus élevée des acquisitions pourrait expliquer ce résultat ; une métrique pondérée par la difficulté et la qualité reste à construire.

### 7.6. Divergence de la valeur économique

![Figure 10](figures/figure-213-FR.png)

*Figure 10 — Avantage net cumulé de P5 sur P3C, P4 et P4 renforcé. Unités synthétiques, régime central.*

*Tableau 25 — Écart brut et net de P5 sur P3C, par période.*

| Période | Écart brut P5−P3C | Écart net P5−P3C | Écart net cumulé |
| --- | --- | --- | --- |
| 1–5 | 113,9 | 83,2 | 83,2 |
| 6–10 | 200,1 | 162,0 | 245,2 |
| 11–15 | 222,3 | 183,6 | 428,7 |
| 16–20 | 256,6 | 218,4 | 647,1 |

L’écart net P5−P3C croît de 83,2 unités pendant les cinq premières années à 218,4 unités pendant les cinq dernières, et atteint 647,1 unités cumulées. Ce résultat est très différent du plafonnement observé dans le rejeu à espace fixe. La trajectoire n’est toutefois pas exponentielle : la valeur annuelle fluctue selon les vagues de nouveaux problèmes, la validation et le coût de la recherche. P4 renforcé suit une trajectoire proche de P5.

### 7.7. Attribution des gains et robustesse

![Figure 11](figures/figure-218-FR.png)

*Figure 11 — Différences de valeur nette cumulée P5 moins le comparateur, régime central. Intervalles t appariés à 95 % sur 40 mondes, sans correction de multiplicité.*

Retirer le réinvestissement réduit la valeur nette moyenne de P5 de 434,3 unités (IC à 95 % : 361,7–506,9) ; retirer le ciblage de la recherche la réduit de 167,0 unités (125,2–208,8). Retirer la micro-mission de calibration augmente au contraire la moyenne de 16,0 unités, avec un intervalle couvrant zéro ; retirer le transfert adaptatif l’augmente de 12,2 unités, avec un intervalle couvrant également zéro. Les deux derniers mécanismes ne démontrent donc pas ici un bénéfice propre. Les ablations sont conditionnelles à la présence des autres composants ; leurs effets ne sont pas additifs.

*Tableau 26 — Comparaison de P5 avec les autres architectures selon le régime.*

| Régime | P5/P3C | P5/P4 | P5/P4 renforcé | IC écart P5−P4 renforcé |
| --- | --- | --- | --- | --- |
| Central | +23,7 % | +22,7 % | −0,8 % | [-82,0 ; 30,0] |
| Modèle fidèle | +26,1 % | +22,2 % | +0,2 % | [-34,3 ; 44,9] |
| Faible transfert | +24,4 % | +23,1 % | +0,9 % | [-15,3 ; 85,1] |
| Rupture | +28,7 % | +27,0 % | +0,1 % | [-37,1 ; 44,0] |

P5 surpasse les comparateurs P3C et P4 dans les quatre régimes, mais son écart à P4 renforcé reste compatible avec zéro dans tous les cas. La recherche ciblée et le réinvestissement doivent donc être considérés comme des mécanismes à part entière, et non comme une prime attribuée par défaut au MIN ou au transfert. Une différence d’architecture ne suffit pas à démontrer une différence de performance. Cela motive un test indépendant du MIN en tant que source de méthodes.

### 7.8. Économie de résolution et qualité de réutilisation

Le bilan du graphe de 360 familles permet maintenant de comptabiliser les économies de réutilisation à partir des usages effectivement réalisés par le programme, et non d’un taux de réutilisation exogène. La maintenance, les tests, les contrôles, le calcul, l’expertise et la coordination sont facturés séparément. La dépense de recherche supplémentaire est incluse dans les tests complets ; elle ne doit pas être déduite une seconde fois.

*Tableau 27 — Réemplois et économie conditionnelle de résolution à vingt ans.*

| Architecture | Réutilisations | Économie brute conditionnelle | Coût sans réemploi* | Coût observé | Proche optimum** |
| --- | --- | --- | --- | --- | --- |
| P0 | 26,7 | 3,2 | 209,2 | 206,0 | 80,1 % |
| P1 | 34,8 | 4,2 | 226,0 | 221,8 | 80,2 % |
| P3C | 829,4 | 99,5 | 334,2 | 234,6 | 90,1 % |
| P4 | 856,1 | 102,7 | 352,7 | 250,0 | 86,2 % |
| P4 renforcé | 1 191,1 | 142,9 | 520,1 | 377,1 | 86,5 % |
| P5 | 1 184,5 | 142,1 | 522,6 | 380,5 | 86,8 % |

** Contrefactuel comptable à demandes traitées et décisions inchangées : chaque contrôle de réutilisation est remplacé par un test complet. ** Part des réutilisations dont la valeur est à moins de 0,10 unité de l’optimum réel synthétique.*

P5 réutilise 1 184,4 capacités-usages sur vingt ans, contre 829,4 pour P3C et 856,1 pour P4. Un contrôle coûte 0,03 unité au lieu de 0,15 pour un test complet : l’économie brute conditionnelle de P5 vaut 1 184,45 × 0,12 = 142,13 unités, contre 99,53 pour P3C. L’économie relative sur les tests de résolution répétée est donc liée aux usages et non à un pourcentage imposé. P5 réalise davantage de recherches et supporte un coût global supérieur ; ces économies n’impliquent pas une baisse du coût total.

Le contrefactuel de 522,60 unités de coût sans réemploi pour P5 est comptable : il ne simule pas ce que le système aurait décidé s’il avait refait tous les tests. La qualité des solutions n’est pas identique par construction. Environ 86,8 % des réutilisations P5 sont proches de l’optimum, contre 90,1 % pour P3C, sur des demandes de compositions et complexités différentes. Une étude de non-infériorité à tâches identiques reste nécessaire. Les 142,13 unités ne sont donc pas un bénéfice net certain, et ne sont pas additionnées à la valeur nette : les contrôles moins coûteux sont déjà inclus dans les dépenses observées.

### 7.9. Coûts estimés par nature

*Tableau 28 — Ventilation des charges du graphe élargi, par architecture.*

| Système | Tests | Contrôles | Calcul | MIN | Validation | Mainten. | Coord. | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | 188,5 | 0,8 | 0,0 | 0,0 | 9,0 | 7,7 | 0,0 | 206,0 |
| P1 | 187,5 | 1,0 | 13,3 | 0,0 | 10,4 | 9,6 | 0,0 | 221,8 |
| P3C | 161,2 | 24,9 | 0,0 | 0,0 | 16,1 | 19,5 | 13,0 | 234,6 |
| P4 | 159,5 | 25,7 | 15,7 | 0,0 | 16,1 | 19,9 | 13,0 | 250,0 |
| P4 renforcé | 252,1 | 35,7 | 22,9 | 0,0 | 24,7 | 28,7 | 13,0 | 377,1 |
| P5 | 251,6 | 35,5 | 22,6 | 5,0 | 24,3 | 28,4 | 13,0 | 380,5 |

La progression de P5 implique une hausse des dépenses directes de recherche et de validation : ses tests complets représentent 251,6 unités, contre 161,2 pour P3C. Il supporte en outre 22,6 unités de simulation, 5,0 d’expertise, 24,3 de validation, 28,4 de maintenance et 13,0 de coordination, ainsi que 35,5 de contrôles. Cette structure reflète uniquement les postes retenus par le simulateur. Elle ne constitue pas un devis de MTI.

### 7.10. Dénominateurs et seuils de rentabilité

Soit B(i) la valeur brute synthétique des interventions et C(i) leur coût total ; V(i) = B(i) − C(i). Le gain net supplémentaire sur la référence vaut N(i) = V(i) − V(0). Trois comparaisons doivent rester distinctes : le taux de variation de la valeur nette du périmètre V(i)/V(0) − 1 ; le taux de variation de cette valeur par rapport à une autre architecture V(i)/V(j) − 1 ; et le rapport des suppléments N(i)/N(1) − 1. Les ratios sont publiés avec les montants absolus. La valeur conventionnelle totale de l’économie ne figure pas dans le graphe : ces ratios sont des résultats sur des interventions synthétiques, pas des taux de croissance territoriale.

Dans le régime central, P5 produit 2 335,9 unités nettes de plus que P0, contre 290,4 pour P1. Le rapport des suppléments est de 8,04, soit +704,4 % ; il est amplifié par le faible supplément du comparateur P1. Sur le même périmètre, la valeur nette de P5 dépasse celle de P3C de 23,7 % et celle de P4 de 22,7 %. Elle est inférieure de 0,8 % à celle de P4 renforcé, un écart non significatif. Le résultat de P5/P0, +224,0 %, ne doit surtout pas être interprété comme une augmentation de PIB : la base commune de l’activité conventionnelle est omise.

Le gain brut marginal de P5 sur P3C vaut 792,9 unités ; le surcoût marginal vaut 145,8, d’où un gain net marginal de 647,1. À performances brutes inchangées, le coût total de P5 pourrait atteindre environ 1 027,6 unités avant d’annuler son avantage sur P3C. En revanche, pour égaler P4 renforcé, P5 devrait réduire ses coûts d’environ 26,0 unités ou améliorer sa valeur brute d’autant. Cette analyse de seuil n’est pas une nouvelle simulation et n’implique pas que la réduction de coût soit réalisable.

### 7.11. Bilan comparatif à vingt ans

![Figure 12](figures/figure-237-FR.png)

*Figure 12 — Valeur brute des interventions décomposée entre coûts estimés et valeur nette, régime central du graphe élargi.*

*Tableau 29 — Bilan économique du graphe élargi dans le régime central.*

| Architecture | Valeur brute | Coûts estimés | Valeur nette | Supplément net / P0 | Multiple du supplément P1 |
| --- | --- | --- | --- | --- | --- |
| P0 | 1 248,6 | 206,0 | 1 042,6 | 0,0 | Réf. |
| P1 | 1 554,8 | 221,8 | 1 333,0 | 290,4 | 1,00 |
| P3C | 2 966,0 | 234,6 | 2 731,4 | 1 688,8 | 5,82 |
| P4 | 3 003,4 | 250,0 | 2 753,4 | 1 710,8 | 5,89 |
| P4 renforcé | 3 781,6 | 377,1 | 3 404,4 | 2 361,8 | 8,13 |
| P5 | 3 758,9 | 380,5 | 3 378,5 | 2 335,9 | 8,04 |

Ce bilan est celui du graphe élargi, distinct du rejeu à espace fixe et du banc de propositions extérieures. Les coûts et économies y sont comptabilisés une seule fois. La production de capacités, le transfert et les bénéfices de coordination sont représentés de manière stylisée, sans bilan macroéconomique des investissements, sans revenus extérieurs et sans actualisation financière. Les trois expériences ne sont pas additionnées.

L’écart P5–P4R du régime central demeure négatif, mais son intervalle couvre zéro. La programmation stratégique et le réinvestissement sont les deux principaux facteurs d’attribution observés dans ce banc. Ils font déjà de P4R une architecture avancée et expliquent pourquoi la comparaison P5/P4R ne doit pas être confondue avec la comparaison territoriale sans/avec MTI. L’avantage propre de la compilation, du transfert et de l’expertise extérieure doit être mesuré séparément.

## 8. Gouvernance intersectorielle : la complexité amplifie-t-elle l’avantage ?

L’optimum territorial n’est généralement pas la somme des optimums sectoriels. Une décision sur le pompage peut modifier la demande électrique, les coûts agricoles et la continuité d’autres services. Une décision de logistique peut affecter le stockage frigorifique, la demande énergétique et la distribution alimentaire. Pour dix secteurs, 45 interactions bilatérales sont possibles ; dix options par secteur donnent 10¹⁰ combinaisons. La difficulté ne tient cependant pas au seul nombre de combinaisons : certaines structures de coûts se décomposent et permettent des méthodes exactes très efficaces. Deux bancs distinguent donc taille combinatoire et intensité des interactions.

### 8.1. Premier contrôle : grande taille, structure simplifiée

Le premier banc comporte cinq tailles (3, 5, 7 ou 10 secteurs et 5 ou 10 options par secteur), deux intensités d’interaction, douze mondes par configuration et dix contextes par monde, soit 1 200 contextes. Les interactions bilinéaires sont organisées en deux cliques reliées par une arête, avec 21 coefficients au maximum. L’optimum exact est calculé par conditionnement des extrémités du pont ; quinze cas plus petits sont contrôlés par énumération. P0 ne connaît que les bénéfices directs, P1 exploite une partie des interactions, P3C apprend un modèle avec 80 observations synthétiques de terrain et une recherche locale. Un optimiseur classique exact utilise les mêmes informations que P3C. P4 fidèle apprend à partir de 10 000 observations virtuelles d’un modèle correctement spécifié ; des variantes biaisées explorent des budgets de 100 à 100 000 observations.

![Figure 13](figures/figure-246-FR.png)

*Figure 13 — Part moyenne de la valeur optimale selon la taille de l’espace des choix, régime d’interdépendances fortes. Les cinq tailles utilisent douze mondes et dix contextes par monde. Le comparateur « Classique exact » optimise le modèle appris à partir des informations de P3C.*

*Tableau 30 — Contrôle à dix secteurs et dix options, interactions fortes.*

| Méthode | Part de valeur optimale | Fréquence exacte |
| --- | --- | --- |
| P0 | 71,30 % | 0,00 % |
| P1 | 83,57 % | 1,67 % |
| P3C | 98,61 % | 35,00 % |
| Classique exact | 99,50 % | 44,17 % |
| P4 fidèle | 100,00 % | 95,83 % |

P0 exploite 71,30 % de la valeur optimale dans le problème le plus grand ; P3C atteint 98,61 % et l’optimiseur classique exact 99,50 %. Le modèle fidèle entraîné atteint 99,9965 % de la valeur optimale, mais seulement 95,83 % de solutions exactement optimales. Le volume combinatoire ne suffit pas à isoler un avantage du Game Learning : un modèle bien informé et un algorithme exact peuvent exploiter efficacement une structure mathématique simple.

### 8.2. Second banc : interactions denses et effets croisés

Le second environnement comprend dix secteurs, trois options par secteur dont l’inaction (59 049 portefeuilles), 45 interactions bilatérales, dix interactions triples et 260 coefficients. Les valeurs d’interaction dépendent des choix spécifiques de chaque secteur. Trois intensités (0,25 ; 1,50 ; 2,50) sont testées sur six mondes et vingt contextes par monde, puis sur six nouveaux mondes par intensité. La taille a été réduite par rapport au plan initial pour respecter les ressources de calcul. P3C apprend sur 80 observations de terrain et optimise exactement son modèle. P4 apprend sur des observations virtuelles d’un modèle biaisé ; P4 fidèle dispose de 100 000 observations virtuelles correctement spécifiées. La variante recalibrée ajoute les 80 observations locales ; P5 ajoute une information experte bruitée sur 25 % des coefficients. Ces labels désignent les fonctions effectivement testées, non les architectures intégrales.

![Figure 14](figures/figure-252-FR.png)

*Figure 14 — Influence de l’intensité des interdépendances sur la part de valeur optimale. Moyennes des deux séries réunies : douze mondes par intensité et vingt contextes par monde. L’optimum exhaustif est réservé à l’évaluation.*

*Tableau 31 — Part de la valeur optimale, deux séries combinées.*

| Architecture | Faibles | Fortes | Très fortes |
| --- | --- | --- | --- |
| P0 | 91,02 % | 46,23 % | 32,03 % |
| P1 | 92,96 % | 72,79 % | 66,28 % |
| P3C | 95,57 % | 84,36 % | 82,70 % |
| P4 100000 | 99,11 % | 94,74 % | 93,27 % |
| P4 renforcé | 98,65 % | 98,01 % | 97,44 % |
| P5 | 98,78 % | 98,25 % | 97,71 % |
| P4 fidèle | 100,00 % | 100,00 % | 100,00 % |

*P4 100000 = modèle biaisé après 100 000 observations virtuelles ; P4 renforcé désigne ici le modèle biaisé recalibré par les observations synthétiques de terrain.*

Lorsque les interactions sont fortes, P0 atteint 46,23 %, P1 72,79 %, P3C 84,36 % et P4 fidèle 100 % de la valeur optimale. Pour les interactions très fortes, P0 descend à 32,03 %. L’architecture fidèle produit une valeur moyenne relative à l’optimum supérieure d’environ 18,5 % à P3C en régime fort et de 20,9 % en régime très fort (rapport des ratios moyens). Ces écarts illustrent une hypothèse conditionnelle : la représentation et l’exploitation des interdépendances peuvent être déterminantes. Ils ne mesurent pas les performances d’équipes humaines réelles.

*Tableau 32 — Fréquence de résolution exactement optimale, régime fort.*

| P0 | P1 | P3C | P4 biaisé | P4 recalibré | P5 | P4 fidèle |
| --- | --- | --- | --- | --- | --- | --- |
| 0,00 % | 2,08 % | 7,50 % | 35,83 % | 53,33 % | 59,58 % | 100,00 % |

Le passage du modèle biaisé au modèle recalibré fait passer la part moyenne de l’optimum de 94,74 % à 98,01 %. Le signal expert additionnel porte cette valeur à 98,25 %. Le modèle fidèle fournit une référence de potentiel (100 % de valeur et de solutions exactes sur les 240 cas forts), pas un concurrent mieux informé à battre par P5. L’entraînement intensif ne corrige pas à lui seul un biais systématique de simulation.

### 8.3. Maîtrise acquise et réutilisation des stratégies

Sur six mondes présentant de fortes interdépendances, un modèle est appris à partir de 100 000 observations virtuelles. Une bibliothèque mémorise ensuite les stratégies distinctes obtenues après 10, 100 et 1 000 parties de planification. Elle sélectionne une stratégie sur la base de son modèle et conserve la proposition sectorielle. Les tests portent sur 200 contextes inédits et 200 contextes hors distribution par monde, soit 1 200 de chaque type. Les 59 049 portefeuilles constituent la référence exhaustive, non un nombre d’épisodes d’entraînement.

*Tableau 33 — Maîtrise et réemploi dans le modèle fidèle.*

| Parties virtuelles | Stratégies mémorisées | Valeur / optimum, inédit | Exact, inédit | Exact, hors distribution |
| --- | --- | --- | --- | --- |
| 10 | 2,8 | 99,747 % | 85,42 % | 45,75 % |
| 100 | 7,0 | 99,972 % | 95,50 % | 66,33 % |
| 1000 | 13,0 | 99,998 % | 98,08 % | 76,92 % |

Après mille parties, le réemploi examine en moyenne treize stratégies mémorisées et une proposition sectorielle, contre 59 049 combinaisons dans la référence exhaustive : environ 4 218 fois moins de candidats à examiner. La qualité est 99,998 % de valeur optimale sur les nouveaux contextes et 99,65 % hors distribution ; la fréquence exacte tombe toutefois de 98,08 % à 76,92 %. Cette réduction de candidats n’équivaut pas à une mesure du temps de calcul économisé par rapport au meilleur algorithme classique ; la vérification du contexte reste nécessaire.

### 8.4. Rejeu dynamique annuel sur vingt ans

*Tableau 34 — Valeur d’intervention cumulée avant coûts d’architecture, décisions annuelles myopes.*

| Architecture | Faibles | Fortes | Très fortes |
| --- | --- | --- | --- |
| P0 | 154,64 | 153,99 | 153,47 |
| P1 | 159,26 | 235,78 | 309,27 |
| P3C | 161,13 | 264,75 | 359,73 |
| P4 100000 | 167,95 | 297,84 | 413,16 |
| P4 renforcé | 166,64 | 307,15 | 428,17 |
| P5 | 166,55 | 308,30 | 430,70 |
| P4 fidèle | 168,83 | 311,97 | 437,30 |

Les décisions modifient un stock de capital sectoriel. La politique demeure myope : elle choisit à chaque date sur un pas de temps et ne résout pas la trajectoire à vingt ans. Les coûts d’investissement immédiats sont partiellement inclus ; ceux propres aux architectures ne le sont pas. En régime fort, P5 produit 308,30 unités contre 153,99 pour P0, 235,78 pour P1 et 264,75 pour P3C ; son surcoût maximal compatible avec un avantage net à valeur brute inchangée est donc respectivement de 154,31 ; 72,52 et 43,55 unités. Le résultat motive un jeu de trajectoires plutôt qu’un simple rejeu annuel.

## 9. Apprendre à optimiser les trajectoires de développement

### 9.1. Deux environnements de planification

L’apprentissage de la gouvernance territoriale doit intégrer les conséquences à long terme des décisions. Deux jeux discrets sont construits : un premier avec trois secteurs, 125 états, sept actions et neuf coefficients ; un second avec cinq secteurs, 243 états, seize actions et quarante coefficients. Chaque jeu utilise 120 mondes pour chacun de trois régimes d’interdépendance et un horizon de vingt ans. Les seize actions du second jeu engendrent théoriquement 16²⁰ séquences, mais la programmation dynamique exploite la structure des états et permet un optimum exact. Le scénario futur et la dynamique des stocks sont connus des planificateurs ; cette hypothèse favorable n’est pas réaliste pour un territoire.

Dans le premier jeu, le contrôle à horizon égal révèle que l’essentiel du gain est accessible par planification classique. En interdépendances très fortes, les moyennes des parts de valeur à vingt ans atteignent 96,49 % pour P0, 99,90 % pour P3C et 99,84 % pour P4. À deux ans, ces valeurs ne sont que de 32,72 %, 33,03 % et 32,78 %. Le bénéfice d’un horizon long ne doit pas être attribué à tort à l’apprentissage intensif. Le second jeu introduit des interactions positives et négatives, ainsi que des investissements concurrents.

### 9.2. Comparaison à horizon égal et principe additif

Le second jeu utilise 3 000 observations virtuelles, 60 observations synthétiques de terrain, 12 informations expertes supplémentaires pour le modèle enrichi et 100 observations indépendantes de validation. P4R et P5 partagent la même information et le même modèle initial. P5 systématique adopte le modèle enrichi ; P5 prudent conserve le plan de P4R et n’adopte le plan alternatif que si la borne inférieure estimée du gain est positive. Le véritable évaluateur ne participe pas à cette sélection. Les coûts des investissements sont déjà retranchés de la valeur, mais les coûts d’expertise et de validation spécifiques restent à estimer.

*Tableau 35 — Part moyenne de la valeur optimale, horizon de vingt ans identique.*

| Architecture | Faibles | Fortes | Très fortes |
| --- | --- | --- | --- |
| P0 | 98,73 % | 82,52 % | 62,23 % |
| P3C | 97,74 % | 96,49 % | 95,24 % |
| P4 renforcé | 96,54 % | 97,60 % | 98,71 % |
| P5 systématique | 98,09 % | 98,96 % | 99,36 % |
| P5 prudent | 97,08 % | 98,17 % | 99,00 % |

![Figure 15](figures/figure-273-FR.png)

*Figure 15 — Trajectoires cumulées des investissements et interventions, modèle à cinq secteurs et interdépendances très fortes. Cent vingt mondes. Coûts d’investissement déduits, coûts d’architecture non déduits.*

En régime très fort, P0, qui connaît exactement les paramètres directs mais ignore les interactions, atteint 62,23 % de valeur optimale. P4R atteint 98,71 % et P5 prudent 99,00 %. P5 prudent trouve exactement la meilleure valeur dans 17,5 % des mondes, contre 14,17 % pour P4R. Il faut donc distinguer les deux mesures. La valeur moyenne cumulée de P5 prudent est de 295,00 unités contre 192,66 pour P0 (+53,1 %), 285,11 pour P3C et 294,32 pour P4R. Les rapports de valeurs moyennes diffèrent des moyennes des rapports par monde.

Le contrôle du principe d’inclusion est instructif : sur les 360 configurations des trois régimes, P5 systématique fait moins bien que P4R dans 20,56 % des cas. P5 prudent ne régresse que dans un cas sur 360 (0,28 %, perte de 0,053 unité). Il ne s’agit pas d’une garantie de non-régression et le coût complet de la validation n’est pas inclus. À faible interdépendance, P0 peut être meilleur que les variantes enrichies : la précision du modèle sectoriel et la faiblesse des interactions limitent l’intérêt marginal d’un dispositif plus complexe.

### 9.3. Bibliothèque de politiques territoriales et méta-choix des apprentissages

Un test de réutilisation conserve les politiques optimales calculées dans un modèle fidèle. Six mondes, cinquante contextes virtuels d’entraînement et quinze contextes de test par monde dans deux régimes (180 problèmes indépendants) permettent de comparer 1, 10 et 50 politiques mémorisées. Dans les contextes comparables, la qualité de trajectoire passe de 85,36 % à 90,79 % puis à 92,42 %. Dans les contextes modifiés, elle passe de 80,14 % à 86,30 % puis 88,48 %. Cinquante politiques demandent environ 1 000 décisions successives contre 77 760 évaluations état-action en programmation dynamique complète. Le gain de calcul n’est pas mesuré à qualité égale. La taille du test a été réduite après dépassement des ressources de calcul ; une politique généralisable reste à apprendre.

Un banc complémentaire porte sur le choix des apprentissages : 120 familles prédéfinies à cinq niveaux de complexité, douze demandes par an, trois tentatives d’acquisition annuelles et un réinvestissement plafonné commun. Trente politiques candidates sont comparées sur 300 mondes d’entraînement, 300 de validation, puis 600 de test. La réussite est probabiliste et la valeur de résolution fixée à 60 % sans maîtrise, 100 % avec maîtrise. Ces deux pourcentages sont des hypothèses de ce seul banc, non les résultats du jeu de trajectoires.

*Tableau 36 — Méta-choix des acquisitions : comparaison sur 600 mondes indépendants.*

| Indicateur | P4R | P5 candidat | P5 prudent |
| --- | --- | --- | --- |
| Stock de capacités | 6,75 | 7,65 | 6,75 |
| Réemplois | 26,72 | 29,27 | 26,72 |
| Profondeur maximale moyenne | 0,39 | 0,67 | 0,39 |
| Valeur brute | 526,18 | 529,90 | 526,18 |
| Coûts acquisition | 22,17 | 25,45 | 22,17 |
| Coûts résolution | 65,59 | 64,97 | 65,59 |
| Coûts pilotes | 0,00 | 0,30 | 0,00 |
| Valeur nette | 438,42 | 439,17 | 438,42 |

Le candidat acquiert 13,3 % de capacités supplémentaires mais n’apporte que 0,17 % de valeur nette supplémentaire. L’écart moyen de validation est +0,095 unité ; sa borne inférieure unilatérale approximative à 95 % est −0,644. La règle prudente conserve donc la politique de P4R. Les coûts globaux du méta-entraînement et de développement ne sont pas inclus. Les deux jeux restent indépendants à ce stade ; une économie de résolution ne produit pas mécaniquement une meilleure trajectoire sans modéliser les acquisitions et leurs effets sur les choix accessibles.

### 9.4. Coupler les deux jeux : déplacer la frontière des possibles

Le modèle couplé comprend trois secteurs et quatre capacités (eau, énergie, logistique et optimisation eau-énergie, cette dernière exigeant les deux capacités sectorielles). Les trois stocks sectoriels prennent trois niveaux ; les quatre capacités sont binaires, soit 432 états nominaux. Neuf actions sont possibles, certaines interdites selon l’état. Une acquisition mobilise une année, comporte un coût et peut échouer ; elle augmente ensuite la production, réduit les coûts d’exploitation ou débloque un investissement conjoint. La programmation dynamique stochastique calcule la politique maximisant l’espérance de valeur. Les références dites oracles connaissent les paramètres et la demande future mais pas les réalisations aléatoires futures. Les valeurs publiées sont réalisées en moyenne par ces politiques.

Le protocole comprend 160 mondes d’entraînement, 200 de validation, 600 de test indépendant et huit politiques, soit 96 000 relevés annuels. P4R et P5 ont les mêmes possibilités d’acquisition et le même planificateur ; P5 dispose d’une estimation extérieure et d’un indicateur pilote indépendant. La règle de consultation est sélectionnée sur entraînement, puis soumise à une borne inférieure unilatérale approximative sur validation. Si elle est négative, P5 prudent conserve P4R. Le modèle ne simule ni obsolescence des capacités ni création libre de nouvelles technologies ; la demande future est connue de tous les planificateurs.

![Figure 16](figures/figure-285-FR.png)

*Figure 16 — Déplacement de la frontière des possibles par acquisition de capacités. Moyennes cumulées sur 600 mondes. Les optima sont les valeurs réalisées par les politiques maximisant l’espérance de valeur, à capacités fixes ou évolutives.*

L’optimum à capacités constantes atteint 82,31 unités, contre 93,63 à capacités évolutives (+13,76 %). Les investissements d’apprentissage créent une perte relative dans les premières années (−9,85 unités à dix ans), qui se résorbe vers la quinzième année et devient un avantage de 11,32 à vingt ans. Le déplacement de l’optimum ne résulte pas d’une comparaison entre algorithmes jouant au même jeu : c’est l’extension des actions accessibles, après acquisition de capacités, qui modifie l’optimum du modèle.

*Tableau 37 — Bilan économique du modèle couplé, vingt ans.*

| Architecture | Valeur brute | Coûts comptabilisés | Valeur nette |
| --- | --- | --- | --- |
| P0 fixe | 112,34 | 30,40 | 81,94 |
| P4R fixe | 112,62 | 30,32 | 82,31 |
| P4R évolutif | 131,35 | 40,96 | 90,38 |
| P5 systématique | 132,03 | 42,57 | 89,47 |
| P5 adaptatif candidat | 132,77 | 41,83 | 90,94 |
| P5 prudent | 131,35 | 40,96 | 90,38 |
| Optimum évolutif | 135,40 | 41,76 | 93,63 |

*Les coûts incluent investissement, acquisition, exploitation et expertise simulée, mais pas les coûts fixes complets de l’IA ni du méta-entraînement.*

*Tableau 38 — Coûts d’acquisition et économies d’exploitation, modèle couplé.*

| Indicateur | P4R fixe | P4R évolutif | P5 adaptatif |
| --- | --- | --- | --- |
| Coût d’acquisition | 0,00 | 14,34 | 14,44 |
| Coûts d’exploitation | 16,00 | 12,61 | 12,52 |
| Économies d’exploitation | 0,00 | 3,39 | 3,48 |
| Expertise | 0,00 | 0,00 | 0,84 |
| Stock de capacités à vingt ans | 0,00 | 2,00 | 2,08 |

P4R accroît sa valeur nette de 9,81 % en acquérant des capacités, sans que cette faculté soit réservée à P5. Le candidat P5 apporte encore environ 0,55 unité (+0,61 % ; IC apparié approximatif à 95 % [−0,08 ; +1,19]), mais la borne inférieure de validation est négative (−1,078). P5 prudent conserve P4R. Les économies d’exploitation de 3,39 et 3,48 unités figurent déjà dans les coûts : les ajouter aux bénéfices serait un double comptage. Le P0 fixe du banc n’est pas un scénario complet de la Martinique sans MTI ; il constitue un contrôle mathématique de la frontière à capacités constantes.

## 10. Recombinaison des capacités et valeur marginale du MIN

Le modèle couplé montre qu’acquérir de nouvelles capacités élargit l’espace des choix, mais il suppose que les technologies candidates sont déjà identifiées. Il reste à examiner comment des connaissances nouvelles peuvent être découvertes et à quelles conditions l’intelligence humaine distribuée conserve un intérêt lorsque l’IA dispose déjà d’une vaste base documentaire et de moteurs de recherche. Deux expériences complémentaires examinent l’accès à une méthode extérieure et la découverte progressive de recombinaisons.

### 10.1. Une expertise qui apporte des méthodes, et non seulement des paramètres

Le graphe précédent ne représente l’expertise que comme une correction de coefficient. Pour tester une fonction plus proche du MIN du Livre blanc, un troisième banc construit 63 stratégies d’intervention à partir de sept ressources élémentaires, combinables seules, par deux ou par trois (7 + 21 + 35), auxquelles s’ajoute l’option conventionnelle. Les contributions individuelles, synergies et coûts de complexité déterminent la valeur de chaque combinaison. Toutes les stratégies peuvent être proposées par toutes les architectures ; aucune n’est réservée à l’expert. Les 40 mondes traitent trente problèmes inédits par an pendant vingt ans, dans les trois secteurs.

Une bibliothèque extérieure contient 80 problèmes indépendants par secteur, étudiés avant le test. Pour chaque problème source, seize stratégies ont été examinées avec des mesures bruitées ; la bibliothèque conserve la stratégie jugée la meilleure et son contexte. Elle n’est pas construite à partir des résultats du problème cible. Les contextes sources obéissent soit à des mécanismes proches des mécanismes cibles, soit à des coefficients principaux différents (les règles de composition et certaines synergies restent communes). L’expert recherche les trois contextes les plus proches et propose une méthode non encore suggérée, lorsque c’est possible. La similarité des descripteurs ne suffit pas à garantir la transférabilité.

Le moteur de base P4 propose une stratégie d’exploration ordinaire et deux stratégies issues d’une recherche virtuelle sur un sous-ensemble des combinaisons. Les observations locales servent à corriger le modèle par secteur et par méthode. P4 + recherche propose une quatrième stratégie issue d’un sous-ensemble virtuel supplémentaire. P5 avec MIN propose à la place une stratégie extérieure, ou revient à la recherche virtuelle si celle-ci est redondante. Tous conservent l’option conventionnelle et les trois propositions de base. Les propositions distinctes sont testées avec une observation bruitée ; la stratégie dont l’estimation est la plus élevée est adoptée si elle dépasse la référence.

P5 adaptatif sélectionne une route parmi trois possibilités : arrêter après les trois propositions, lancer la recherche virtuelle supplémentaire ou solliciter le MIN. La décision repose sur le bénéfice marginal bruité observé lors des demandes précédentes, coûts déduits, avec un terme d’exploration. La valeur réellement obtenue et l’optimum restent réservés au dispositif d’évaluation. Chaque test coûte 0,15 unité, les évaluations virtuelles de base 0,024, la recherche supplémentaire 0,008 et la consultation 0,08. Le coût de constitution de la bibliothèque extérieure est supposé déjà supporté par les acteurs sources ; un coût d’accès et de documentation réel pourrait modifier les résultats.

### 10.2. Résultats : avantage conditionnel et adaptation

![Figure 17](figures/figure-300-FR.png)

*Figure 17 — Valeur nette cumulée dans le banc de propositions extérieures, 600 problèmes par monde, 40 mondes par régime. Le comparateur P4 + recherche est distinct du P4 renforcé du graphe intégré.*

*Tableau 39 — Résultats du banc indépendant de méthodes extérieures.*

| Contextes | Architecture | Brut | Coût | Net | Consultations |
| --- | --- | --- | --- | --- | --- |
| Proches | P4 | 1 221,2 | 284,4 | 936,8 | 0,0 % |
| Proches | P4 + recherche | 1 317,6 | 379,2 | 938,4 | 0,0 % |
| Proches | P5 avec MIN | 1 486,8 | 422,4 | 1 064,4 | 100,0 % |
| Proches | P5 adaptatif | 1 442,9 | 408,9 | 1 034,0 | 70,1 % |
| Différents | P4 | 1 221,2 | 284,4 | 936,8 | 0,0 % |
| Différents | P4 + recherche | 1 317,6 | 379,2 | 938,4 | 0,0 % |
| Différents | P5 avec MIN | 1 278,1 | 422,4 | 855,7 | 100,0 % |
| Différents | P5 adaptatif | 1 319,6 | 379,8 | 939,8 | 10,9 % |

Lorsque les mécanismes des contextes sont proches, le MIN systématique produit 126,0 unités nettes de plus que P4 + recherche (+13,4 % ; IC à 95 % : 106,6–145,4). Lorsque les mécanismes diffèrent, il produit 82,7 unités de moins (−8,8 % ; IC : −96,8 à −68,6). L’apport de méthodes extérieures constitue donc une source possible de valeur et une source possible d’erreur. Le bénéfice ne provient pas du droit exclusif d’utiliser une méthode : toutes les architectures ont la même grammaire de combinaisons.

L’orientation adaptative conserve un avantage net de 95,6 unités (+10,2 % ; IC : 75,6–115,6) lorsque les contextes sont proches. Lorsque les contextes diffèrent, son écart moyen est de +1,5 unité (IC : −3,6 à 6,5), compatible avec zéro. Le moteur adaptatif sollicite la bibliothèque sur 420,6 demandes sur 600 (70,1 %) dans le premier régime, contre 65,3 (10,9 %) dans le second. Le système apprend ainsi, à partir de ses propres observations, à limiter une voie d’acquisition peu rentable.

Cette expérimentation comprend 320 trajectoires et 6 400 relevés annuels. Elle opérationnalise une fonction de sélection des voies d’apprentissage, proche des principes AER et CAER de TLA [16] et de la logique de l’IRAT. Elle ne modélise pas toute la diversité des compétences humaines, les coûts d’organisation du réseau, ni la création libre de nouvelles techniques. Le mécanisme adaptatif choisit une route d’information, non les finalités publiques. Ses gains ne doivent pas être ajoutés aux gains du graphe élargi : les environnements, les demandes et les coûts sont différents.

La rentabilité de l’expertise extérieure doit donc être estimée par rapport à la meilleure alternative sans MIN, et non à un acteur privé d’IA. Une méta-analyse de 106 études expérimentales [21] montre que l’association humain–IA n’est pas automatiquement supérieure au meilleur des deux ; lorsque l’IA seule surpasse les humains seuls, l’association peut réduire la performance. Si et al. [22] observent que des idées de recherche générées par IA sont jugées plus originales dans un test en aveugle avec des chercheurs en traitement automatique des langues, mais légèrement moins faisables. Un travail sur la reproductibilité quantitative en sciences sociales [23] montre que des équipes à forte autonomie de l’IA restent en retrait des équipes humaines ou assistées par IA. Ces résultats portent sur des tâches particulières : ils ne permettent pas d’en déduire le taux de substitution des missions du MIN.

### 10.3. Découverte progressive de recombinaisons : protocole

Le troisième jeu économique comprend 18 composants de connaissances et 153 paires latentes, dont trois sont identifiées au départ. Chaque année, les systèmes découvrent des paires, peuvent consulter une source extérieure et réalisent au maximum un essai d’acquisition. Toutes les paires peuvent être découvertes par toutes les architectures, même lorsque l’information est non publique (la probabilité de découverte locale est alors plus faible). Les activités validées produisent des bénéfices à partir de l’année suivante : valeur de production, revenus extérieurs simulés et économies d’exploitation. Le modèle autorise ainsi la découverte de possibilités non identifiées initialement, mais ne crée pas librement de nouvelles familles au-delà de la grammaire des paires.

Le paramètre p module la probabilité de réussite d’un essai et le taux de découverte publique (0,12p). Trois niveaux hypothétiques sont étudiés : 0,60, 0,85, 0,97. La fraction des paires liées à des connaissances non publiques est de 2 %, 10 % ou 25 %. Ces paramètres ne sont ni des taux de résolution réelle des IA, ni des mesures de leurs taux d’optimalité. Le compilateur avancé est représenté par un coefficient de réemploi de 0,55 contre 0,20, modulé par le chevauchement avec les composants maîtrisés ; il réduit les coûts et améliore la probabilité de validation. Ces coefficients sont posés par hypothèse, non appris. Le MIN fournit un signal de rareté bruité et peut révéler une paire pertinente avec une probabilité conditionnelle plus élevée si l’information n’est pas publique. Son coût variable est de 0,35 unité par consultation ; des coûts fixes exploratoires de 0,025 unité/an pour le compilateur et 0,04 pour le MIN actif sont inclus.

Les neuf régimes sont évalués sur 200 mondes d’entraînement, 300 de validation et 600 de test chacun, avec cinq architectures (P4R, P5 sans MIN, P5 avec MIN systématique, sélectif ou prudent). On dispose de 27 000 trajectoires de vingt ans et de quatre relevés par trajectoire (108 000 lignes). Les régimes partagent leurs tirages ; les intervalles sont approximatifs et non corrigés pour comparaisons multiples. La politique sélective est une heuristique de valeur attendue de l’information. La politique prudente n’active le MIN que si la borne inférieure de l’écart de validation est positive ; l’absence de coût fixe irrécupérable en cas de repli est une hypothèse.

### 10.4. La rareté de l’information, plutôt que le volume de missions

![Figure 18](figures/figure-312-FR.png)

*Figure 18 — Contribution marginale nette du MIN sélectif par rapport à P5 sans MIN, après les coûts du réseau dans le modèle. Neuf scénarios, 600 mondes de test chacun.*

*Tableau 40 — Apport marginal du MIN sélectif : valeur nette supplémentaire et IC à 95 %.*

| Paramètre IA | 2 % non publiques | 10 % non publiques | 25 % non publiques |
| --- | --- | --- | --- |
| 0,60 | 0,18<br>[-0,91 ; 1,28] | 1,23<br>[0,06 ; 2,39] | 3,20<br>[1,87 ; 4,53] |
| 0,85 | -0,37<br>[-1,19 ; 0,46] | 0,50<br>[-0,44 ; 1,44] | 3,14<br>[2,22 ; 4,06] |
| 0,97 | -0,17<br>[-0,77 ; 0,42] | 0,99<br>[0,26 ; 1,71] | 3,20<br>[2,40 ; 4,00] |

Le bénéfice est compatible avec zéro dans les trois régimes à 2 % de connaissances non publiques. Dans ceux à 25 %, l’avantage sélectif est positif avec un intervalle ne couvrant pas zéro. Il reste proche de 3,2 unités quand la compétence hypothétique de l’IA progresse de 0,60 à 0,97 : ici, la disponibilité de connaissances rares importe davantage que le paramètre de compétence. Ce constat est conditionnel à la structure du générateur de découvertes et aux probabilités posées ; il n’établit pas une loi générale sur l’évolution du MIN.

À p = 0,97 et 25 % d’informations non publiques, le MIN systématique effectue en moyenne 18,26 consultations (2,35 contributions utiles, coût variable 6,39) contre 5,35 pour le MIN sélectif (1,29 contributions utiles, coût 1,87). La part de contributions utiles augmente de 12,9 à 24,0 % et les consultations diminuent de 70,7 %. La valeur nette passe de 282,47 à 285,14. Dans aucun des neuf scénarios, le MIN systématique ne présente d’avantage positif statistiquement établi. Le MIN sélectif est activé dans le test prudent lorsque la validation le justifie ; le résultat positif d’un candidat en test ne permet pas de modifier rétroactivement la règle de sélection.

*Tableau 41 — Bilan économique du régime p = 0,97 et 25 % de connaissances non publiques.*

| Indicateur | P4R | P5 sans MIN | P5 MIN sélectif |
| --- | --- | --- | --- |
| Capacités acquises | 18,05 | 18,81 | 18,81 |
| Revenus extérieurs | 11,12 | 11,18 | 11,56 |
| Économies d’exploitation | 6,48 | 6,55 | 6,55 |
| Coûts d’acquisition | 10,92 | 9,14 | 9,14 |
| Consultations (coût variable) | 0,00 | 0,00 | 1,87 |
| Valeur brute | 324,26 | 325,03 | 330,90 |
| Coûts totaux | 44,44 | 43,09 | 45,76 |
| Valeur nette | 279,83 | 281,94 | 285,14 |

*Valeurs synthétiques à vingt ans. Le socle commun de production (10 unités/an) et de coûts (2 unités/an) est inclus ; les économies figurent déjà dans les coûts totaux. Pas de calibration en euros.*

L’avantage net de P5 sans MIN sur P4R vaut 2,11 unités dans ce régime, celui du MIN sélectif 3,20, soit 5,31 unités ou +1,90 % au total. Cette décomposition est valable à l’intérieur de ce banc seulement. Les gains de P5 sans MIN sont positifs dans les neuf scénarios, mais reflètent en partie le coefficient d’efficacité du réemploi posé par hypothèse. Il est donc nécessaire de mesurer la productivité effective de l’apprentissage avec des algorithmes distincts, à partir de données communes (section 11).

### 10.5. Le MIN comme réseau d’accès au monde réel

Une IA peut rechercher des publications et des brevets, comparer des expériences documentées, proposer des modèles mathématiques, écrire des programmes et explorer des combinaisons. Les humains et organisations extérieurs peuvent disposer de résultats non publiés, de savoir-faire tacites, d’autorisations d’accès, de données industrielles confidentielles ou de moyens d’essai physiques. Le réseau peut aussi faciliter la coopération avec des laboratoires et entreprises. Une architecture AI Native ne présuppose pas une intervention humaine pour chaque tâche ; elle la mobilise lorsque l’accès direct, la validation ou l’expérience complémentaire présente une valeur marginale.

*Tableau 42 — Exemples de micro-missions dans le domaine portuaire.*

| Mission | Voie a priori à privilégier |
| --- | --- |
| Analyser les publications, comparer des ports et concevoir un simulateur | IA, modèles et données autorisées |
| Explorer les stratégies dans un modèle validé | Moteur de simulation / optimisation |
| Obtenir des données opérationnelles non publiques d’un port | MIN, avec accord des détenteurs |
| Comprendre un échec industriel non documenté | MIN + IA ; validation du retour d’expérience |
| Accéder à un démonstrateur ou à un partenaire de recherche | MIN ; partenariats institutionnels |
| Exploiter les résultats et compiler une capacité réutilisable | IA et LTAA, validation métier |

Une seule contribution extérieure peut être plus précieuse que des centaines d’analyses facilement automatisables. Le dimensionnement du MIN doit donc être fondé sur la valeur marginale des informations et des accès, non sur un objectif de nombre de missions. À titre analytique, si N désigne les missions annuelles, pₐ leur fraction résolue directement par l’IA, q la probabilité de contribution utile du réseau sur les missions résiduelles, G leur valeur moyenne incrémentale, c le coût variable d’une mission et F le coût fixe annuel, alors :

V(MIN) = N(1 − pₐ)(qG − c) − F.

Avec N = 1 000, pₐ = 97 %, q = 30 %, G = 20 000 €, c = 500 € et F = 50 000 € (hypothèses illustratives, non résultats simulés), trente missions résiduelles et neuf contributions utiles attendues représentent 180 000 € de valeur brute, 65 000 € de dépenses et 115 000 € de valeur nette annuelle. La distribution de G, les délais, la capacité à détecter les échecs de l’IA et les coûts irrécupérables doivent être estimés. Le paramètre pₐ de cette formule n’est pas le paramètre p du simulateur de recombinaison.

## 11. Méta-apprentissage : mesurer la productivité de la production d’intelligence

Les expériences précédentes montrent que les gains d’un système peuvent provenir d’un budget supérieur de recherche ou d’un coefficient supposé de réutilisation. Pour établir une amélioration effective de la productivité, il faut apprendre des méthodes à partir d’expériences communes, puis comparer leur performance sur des problèmes indépendants à budget d’observations égal. Aucun MIN n’intervient dans les deux bancs suivants. L’objectif est de séparer la maîtrise des problèmes du coût d’acquisition de cette maîtrise.

### 11.1. Apprendre des structures plutôt que des paramètres isolés

Le banc de transfert statistique définit huit décisions binaires xᵢ ∈ {−1, +1}, 28 interactions bilatérales et 256 actions. Pour chaque tâche, la fonction de valeur est f(x) = φ(x)ᵀθ, où φ contient les huit décisions et les 28 produits xᵢxⱼ (36 coefficients). Les observations sont bruitées par un terme gaussien d’écart-type 0,5. Quatre familles de problèmes sont définies. Dans le régime apparenté, θ varie autour de la moyenne familiale selon six directions latentes communes, plus un bruit résiduel ; dans le régime de rupture, les directions sont remplacées ; dans le régime non structuré, les coefficients varient indépendamment autour de la moyenne. Les sous-espaces latents réels ne sont pas fournis aux algorithmes.

Les cinq méthodes disposent de 320 problèmes sources, 128 observations par problème, soit 40 960 observations communes. Les coefficients des tâches sources sont estimés par régression ridge ; leurs moyennes et covariances par famille sont apprises. P4R utilise une covariance isotrope ou diagonale, P5 une covariance complète régularisée ou un mélange à parts égales de la covariance complète et de sa diagonale. La famille du nouveau problème est connue. Toutes les méthodes utilisent une mise à jour bayésienne linéaire ; elles diffèrent par le patrimoine statistique transféré et, pour une variante, le mode de sélection des observations.

Pour un nouvel essai de descripteur φ, soit m la moyenne courante des coefficients, C leur covariance, y la valeur bruitée observée, σ² = 0,25. La mise à jour est :

g = Cφ / (σ² + φᵀCφ) ;    m′ = m + g(y − φᵀm) ;    C′ = C − gφᵀC.

La sélection active maximise la variance prédictive φᵀCφ parmi 24 candidats tirés aléatoirement et non encore observés. Une variante emploie la sélection aléatoire. La solution recommandée maximise la valeur prédite parmi les 256 actions ; l’optimum et la pire valeur réels sont calculés indépendamment, uniquement pour évaluer Q et le regret. Les représentants P4R diagonal et P5 à covariance mixte avec sélection active sont sélectionnés selon le regret moyen sur 240 problèmes de validation (80 par régime, cinq budgets). Le test indépendant comprend 160 problèmes par régime, soit 480, cinq méthodes et cinq points de mesure, soit 12 000 lignes. Les mêmes tirages d’observations sources et de bruit sont communs aux méthodes. Les différences de nombre d’opérations et de temps de calcul ne sont pas égalisées.

### 11.2. Qualité à budget égal et économie d’observations

![Figure 19](figures/figure-335-FR.png)

*Figure 19 — Qualité moyenne normalisée des solutions dans les problèmes apparentés. Les méthodes retenues ont été sélectionnées sur validation ; 160 problèmes de test de ce régime. La ligne pointillée matérialise 99 % de qualité normalisée.*

*Tableau 43 — Transfert de structure : qualité moyenne et fréquence exacte dans le régime apparenté.*

| Observations | Qualité P4R | Qualité P5 | Exact P4R | Exact P5 |
| --- | --- | --- | --- | --- |
| 4 | 74,89 % | 90,01 % | 5,62 % | 20,00 % |
| 8 | 80,85 % | 96,89 % | 8,75 % | 51,25 % |
| 16 | 89,45 % | 99,07 % | 20,62 % | 71,25 % |
| 32 | 98,12 % | 99,56 % | 61,88 % | 81,25 % |
| 64 | 99,81 % | 99,84 % | 86,25 % | 88,75 % |

P5 dépasse 99 % de qualité moyenne après seize observations, tandis que P4R ne franchit ce seuil qu’au point de mesure de 64 observations. L’économie aux budgets mesurés est donc de 48 observations, soit 75 %. Ce n’est pas un seuil individuel d’arrêt, et les véritables budgets minimaux entre les points de mesure ne sont pas établis. À seize observations, P5 atteint 71,25 % de solutions exactement optimales, contre 20,63 % pour P4R. La meilleure valeur est trouvée beaucoup plus souvent, sans que la fréquence exacte atteigne 99 %. À 64 observations, les deux méthodes convergent en qualité.

Le gain apparié de regret (P4R moins P5) après seize observations vaut 3,199 unités (IC à 95 % : 2,611–3,788) dans le régime apparenté. Les mêmes structures facilitent l’apprentissage de nouveaux problèmes : une covariance complète ou mixte permet d’inférer conjointement plusieurs paramètres à partir d’une observation. Il s’agit d’un transfert appris, et non d’un taux de succès attribué d’avance à P5.

*Tableau 44 — Robustesse au changement de structure : qualité moyenne après seize observations.*

| Régime | P4R | P5 | Écart en points |
| --- | --- | --- | --- |
| Structures communes | 89,45 % | 99,07 % | 9,62 |
| Rupture structurelle | 85,86 % | 85,77 % | -0,09 |
| Faible structure commune | 88,51 % | 87,13 % | -1,38 |

Dans les régimes de rupture et de faible structure commune, les intervalles de l’écart de regret couvrent zéro après seize observations. Le transfert peut être neutre ou négatif. La connaissance de structures communes est donc une capacité dont le domaine de validité doit être compilé. Aucun mécanisme de repli adaptatif n’est implémenté dans ce premier banc.

### 11.3. Méta-apprentissage continu sur vingt ans

La question suivante est de savoir si le système améliore progressivement sa méthode de transfert ou se contente d’exploiter un meilleur patrimoine initial. Le second banc conserve le jeu de huit décisions et 36 coefficients. L’initialisation commune repose sur 320 problèmes de calibration, chacun avec 128 observations, puis quatre tâches de calibration annuelles communes (une par famille, 128 observations chacune). Ces calibrations sont exogènes ; les tâches opérationnelles de test ne nourrissent pas la mémoire. Douze problèmes nouveaux sont traités par monde et par an. Trois régimes (stable, rupture à l’année 11, non structuré) comprennent 24 mondes chacun, soit 72 trajectoires, 17 280 problèmes et 276 480 relevés pour quatre méthodes et quatre budgets de 4, 8, 16, 32 observations. Les budgets sont des checkpoints d’une même séquence, non des répétitions indépendantes. Les intervalles t appariés par période sont calculés à partir des 24 moyennes de monde, conditionnellement à l’initialisation commune.

*Tableau 45 — Méthodes du méta-apprentissage continu (sans MIN).*

| Variante | Actualisation de la méthode |
| --- | --- |
| P4R | Moyennes et variances marginales actualisées à partir de toutes les calibrations. |
| P5-A | Moyennes actualisées ; covariance complète initiale conservée. |
| P5-B | Moyennes et covariance complète actualisées sur tout l’historique. |
| P5-C | Mélange de trois modèles : diagonal, covariance complète historique et covariance récente (20 calibrations par famille), avec pondération par vraisemblance prédictive. |

Les pools de 24 actions et les innovations de bruit sont communs. Chaque méthode sélectionne les observations à partir de sa variance prédictive ; P5-C pondère les modèles en fonction de la vraisemblance des observations du problème cible. La rupture remplace les sous-espaces latents, sans communiquer ces nouveaux sous-espaces aux apprenants. Le calcul de l’optimum exact est réservé à l’évaluation. Ce mécanisme de mélange est adaptatif, mais ne garantit pas la non-régression de P5-C par rapport à P4R.

### 11.4. Stabilité, rupture et résilience

![Figure 20](figures/figure-347-FR.png)

*Figure 20 — Qualité moyenne à seize observations, par période de cinq ans. Dans le régime stable, P5-A et P5-B sont presque confondus ; après une rupture, P5-B et P5-C réapprennent progressivement les structures utiles. Vingt-quatre mondes par régime.*

*Tableau 46 — Régime stable : qualité moyenne à seize observations.*

| Années | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 88,20 % | 99,58 % | 99,60 % | 99,62 % |
| 6–10 | 88,44 % | 99,57 % | 99,60 % | 99,58 % |
| 11–15 | 87,96 % | 99,56 % | 99,58 % | 99,57 % |
| 16–20 | 88,81 % | 99,63 % | 99,61 % | 99,61 % |

*Tableau 47 — Rupture à la onzième année : qualité moyenne à seize observations.*

| Années | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 88,67 % | 99,61 % | 99,62 % | 99,56 % |
| 6–10 | 88,26 % | 99,61 % | 99,62 % | 99,57 % |
| 11–15 | 86,60 % | 85,30 % | 90,00 % | 87,68 % |
| 16–20 | 86,74 % | 86,02 % | 95,36 % | 93,41 % |

*Tableau 48 — Faible structure commune : qualité moyenne à seize observations.*

| Années | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 87,37 % | 87,16 % | 86,64 % | 88,08 % |
| 6–10 | 88,17 % | 87,61 % | 86,39 % | 87,31 % |
| 11–15 | 88,14 % | 87,51 % | 85,94 % | 86,71 % |
| 16–20 | 88,20 % | 87,06 % | 86,26 % | 86,38 % |

Dans le régime stable, P5-A possède déjà l’essentiel de la structure statistique pertinente. P5-B maintient une qualité d’environ 99,6 %, mais n’améliore pas significativement la méthode initiale. Il n’y a pas de croissance continue démontrée de la productivité lorsque les structures sont stables et déjà maîtrisées. Le résultat est différent après rupture : P5-A retombe à 85,30 % dans les années 11–15, puis 86,02 % dans les années 16–20. P5-B atteint 90,00 % puis 95,36 %. Son avantage sur P4R en fin de période est de 8,63 points (écart calculé avant arrondi ; IC t à 95 % : 7,86–9,40), et celui de P5-C de 6,67 points (5,90–7,44). Le méta-apprentissage continu améliore donc la capacité à reconstruire une méthode utile après changement structurel dans ce banc.

En l’absence de structure commune forte, l’apprentissage de covariances non pertinentes ne procure pas d’avantage systématique. P5-B et P5-C présentent même des performances moyennes inférieures à P4R à la fin de la période. Le mélange adaptatif ne suffit pas à éliminer toutes les erreurs de transfert. L’architecture doit associer surveillance de contexte, maintien d’une méthode de référence, validation indépendante et coût d’arrêt explicite.

### 11.5. Productivité observée et économie potentielle

*Tableau 49 — Qualité moyenne et nombre de problèmes atteignant Q ≥ 99 %, régime stable.*

| Observations | Qualité P4R | Qualité P5-B | P4R : Q ≥ 99 | P5-B : Q ≥ 99 |
| --- | --- | --- | --- | --- |
| 4 | 75,49 % | 90,80 % | 342 | 2 158 |
| 8 | 81,08 % | 99,36 % | 573 | 4 788 |
| 16 | 88,35 % | 99,60 % | 1 248 | 5 060 |
| 32 | 97,94 % | 99,76 % | 3 780 | 5 276 |

*5 760 problèmes par architecture dans le régime stable. Q est une qualité normalisée, et non une fréquence de solution exactement optimale.*

P5-B obtient avec huit observations (99,36 %) une qualité supérieure à celle de P4R avec 32 (97,94 %) : le budget d’observation comparé est réduit de 75 %, avec une qualité supérieure. Le seuil de 99 % n’est pas atteint par P4R aux budgets testés (maximum : 32) ; son budget minimal pour ce seuil reste inconnu. À budget de seize observations par problème, 5 060 problèmes sur 5 760 franchissent Q ≥ 99 % avec P5-B, contre 1 248 avec P4R. Le rapport 5 060/1 248 = 4,05 mesure un nombre de problèmes satisfaisant le seuil, à budget d’observations égal ; il ne signifie pas que le stock de capacités opérationnelles réelles est multiplié par quatre. Les coûts communs de calibration (40 960 observations initiales et 512 par monde et par an) et les coûts propres de calcul, de compilation et de validation doivent être pris en compte pour évaluer une productivité économique complète.

Le bénéfice peut prendre deux formes. À qualité visée constante, réduire les observations libère des ressources. À budget constant, améliorer la qualité des décisions peut créer de la valeur. Le même coût libéré ne peut pas être simultanément compté comme économie financière et comme moyen de financer d’autres acquisitions sans déduire la dépense de réinvestissement. Une économie brute de 48 observations par problème transférable, issue du premier banc, peut s’écrire 48Nc, où N est le nombre de nouveaux problèmes transférables et c le coût unitaire. Pour 1 000 problèmes, dont 60 % transférables, à 100 € l’observation et avec 200 000 € de coûts supplémentaires cumulés de méta-apprentissage et de maintenance, l’économie conditionnelle est de 2,68 M€ sur vingt ans. Ces montants en euros sont une illustration indépendante, pas un résultat empirique ni un devis.

À titre de projection, si un budget annuel permet 640 observations et si le coût d’étude d’un jeu est de 64 observations sans transfert et de 16 avec transfert, le nombre de jeux étudiables par an est 640/(64 − 48f), où f est la fraction transférable. Pour f = 60 %, la capacité d’étude passe théoriquement de 10 à 18,18 jeux par an (363,6 contre 200 sur vingt ans). Pour f = 100 %, elle atteint 40 jeux par an. Cette projection suppose des tâches indépendantes, une qualité comparable, des budgets divisibles et l’absence d’autres contraintes. Les jeux étudiés ne sont pas nécessairement des capacités validées. Le banc continu n’intègre pas encore le réinvestissement automatique : le calcul n’est pas un résultat de simulation dynamique.

### 11.6. Réinvestir les économies d’apprentissage : un rejeu économique sur vingt ans

L’étape suivante consiste à éprouver la chaîne causale entre qualité de résolution, productivité de l’apprentissage, réemploi des ressources libérées, patrimoine de capacités et valeur nette. Le banc S10 prolonge le banc continu S9 en réutilisant ses performances individuelles effectivement calculées. Il ne leur applique aucun multiplicateur forfaitaire de 75 %. Deux rejeux sont distingués : S10a isole le mécanisme de méta-apprentissage et de réinvestissement ; S10b réintroduit les sept architectures et des comparateurs conventionnels et individuels plus exigeants. Ces rejeux exploitent les mêmes 72 mondes sous différentes politiques ; ils ne sont pas une réplication indépendante de S9.

*Tableau 50 — Protocole des deux rejeux dynamiques.*

| Paramètre | S10a : isolation | S10b : comparaison élargie |
| --- | --- | --- |
| Horizon et mondes | 20 ans ; 24 par régime | Identiques |
| Régimes | Stable, rupture à l’an 11, faible structure commune | Identiques |
| Opportunités par an | 2 problèmes d’audit ; 10 opérationnels | Identiques |
| Budgets par résolution | 4, 8, 16, 32 observations | Identiques |
| Scénarios / variantes | 9 scénarios × 7 variantes | 11 scénarios × 7 architectures |
| Trajectoires calculées | 4 536 | 5 544 |
| Relevés annuels | 90 720 | 110 880 |

Dans chaque monde, une opportunité j possède une valeur potentielle sⱼ (tirage lognormal de paramètres logarithmiques 0 et 0,35) et un niveau ℓⱼ égal à 0, 1 ou 2, de probabilités respectives 0,5, 0,3 et 0,2. Un niveau supérieur exige deux capacités actives du niveau précédent. Le niveau représente une classe de prérequis, non la dimension mathématique du jeu, qui reste celle des 256 solutions du banc S9. Chaque année, les opportunités sont classées par leur valeur brute potentielle observable. Toutes les architectures disposent des mêmes opportunités et des mêmes tirages d’obsolescence et de réemploi. La qualité Q est celle mesurée dans S9 ou par un algorithme supplémentaire exécuté sur les mêmes problèmes. Elle est normalisée entre le pire résultat et l’optimum exact ; elle n’est ni une fréquence de résolution exacte ni une mesure monétaire empirique.

Une capacité candidate entre dans le patrimoine actif si la solution du problème opérationnel atteint Q ≥ 99 %. La valeur brute immédiate est supposée égale à sⱼ(1 + 0,35ℓⱼh)Q/100, où h représente l’importance des complémentarités (1 en central, 0,5 ou 2 en sensibilité). La persistance et le réemploi sont des hypothèses économiques : une validation sur une instance ne certifie pas la maîtrise généralisable de toute une famille de problèmes. L’obsolescence est de 6 % par an (18 % en stress), et une rupture à l’an 11 retire en moyenne la moitié du stock. Chaque capacité active a une probabilité annuelle de réemploi de 35 %, un retour brut de 0,15sⱼ(1 + 0,35ℓⱼh) et une économie additionnelle de 0,10 par réemploi, relativement au coût de résolution de référence. Un test annule tous les retours récurrents.

### 11.6.1. Règle de réinvestissement et comptabilité

Le budget de base est de 256 observations par an, incluant les audits (64 observations, sauf P5 prudent de S10a : 128). Le budget b ∈ {4, 8, 16, 32} est choisi avant les problèmes opérationnels, sur des audits réservés : premier point dont la qualité moyenne atteint 99 %, à défaut 32. Les six créneaux de recherche planifiés n’épuisent pas nécessairement ce budget. Une fraction r_s des ressources d’observation non consommées finance des créneaux supplémentaires. Indépendamment, une fraction r_g de la valeur nette positive de l’année précédente finance jusqu’à 128 observations additionnelles. Au plus dix opportunités sont traitées par an. Les ressources d’observation non consommées ne constituent pas un revenu, et les observations réinvesties sont effectivement facturées. En central, r_s = r_g = 0,5 pour P4R et P5. Dans S10b, P0 à P4 peuvent également réinvestir, à hauteur de 0,25 ; un test donne à toutes les architectures le même taux de 0,5.

Le prix d’une observation opérationnelle est initialement de 0,04 unité et baisse de 3 % par an pour tous. La validation d’un problème traité coûte 0,10 et la maintenance d’une capacité active 0,045 par an. Les coûts fixes annuels de S10b sont de 0,10 pour P0, 0,18 pour P1, 0,22 pour P3C, 0,25 pour P4/P4R, 0,35 pour P5 sans MIN et 0,38 pour P5. Les architectures organisées supportent 40 960 observations de calibration initiale et 512 par an, au tarif virtuel de 1 % du tarif opérationnel ; P0/P1 ne supportent pas ce coût et bénéficient d’une connaissance exacte des effets directs. S10b augmente également l’allocation commune d’observations de 2,5 % par an (6 % en stress). Ce choix représente un progrès de moyens de calcul, non une prévision des progrès de compétence de l’IA. Aucun de ces coûts n’est calibré en euros.

La valeur nette annuelle est définie par Vₜ = Gₜ + Eₜ − Cₜ, où Gₜ inclut les valeurs des décisions et les retours bruts de réemploi, Eₜ est l’économie additionnelle de réemploi et Cₜ regroupe acquisition, validation, audits, maintenance, calibration, coûts fixes et expertise. Les économies d’observations réduisent directement Cₜ lorsque les observations ne sont pas utilisées ; celles réinvesties génèrent des dépenses d’acquisition et ne sont pas ajoutées une seconde fois à Eₜ. Les flux sont cumulés sans actualisation. La marge attendue d’une année de réemploi du stock final est calculée séparément, sans attrition supplémentaire ; elle n’est pas une valeur d’actif actualisée et n’est pas ajoutée au cumul.

### 11.6.2. Isoler les deux canaux : S10a

P4R utilise les covariances diagonales continuellement réestimées du banc S9 ; P5-A conserve la covariance complète initiale et P5-B l’actualise chaque année. Une variante prudente compare P4R et P5-B sur les deux audits réservés des trois dernières années ; elle mobilise 128 observations d’audit au lieu de 64. Elle active P5-B si le gain apparié moyen à seize observations dépasse deux points et si au moins 67 % des écarts sont positifs. Les trois autres variantes de P5-B neutralisent le réinvestissement, ou ne conservent que l’un des deux canaux. L’optimum synthétique est utilisé pour évaluer les audits et pour valider après résolution ; il n’est pas utilisé pour choisir une solution opérationnelle avant son évaluation.

*Tableau 51 — Valeur nette cumulée (S10a), scénario central, vingt ans.*

| Variante | Apparentées | Rupture | Faible structure |
| --- | --- | --- | --- |
| P4R | 28,94 | 22,27 | 23,91 |
| P5-A initial, deux canaux | 160,20 | 89,74 | 19,31 |
| P5-B sans réinvestissement | 114,55 | 70,99 | 14,13 |
| P5-B économies seules | 160,24 | 91,65 | 14,13 |
| P5-B gains seuls | 157,65 | 90,68 | 15,59 |
| P5-B deux canaux | 161,08 | 93,67 | 15,59 |
| P5 prudent, double audit | 69,65 | 5,83 | -26,30 |

![Figure 21](figures/figure-372-FR.png)

*Figure 21 — Effet du réinvestissement des ressources d’apprentissage dans le régime apparenté (S10a). Patrimoine actif et valeur nette cumulée, en unités synthétiques ; moyennes sur 24 mondes. Le stock est un ensemble de capacités candidates, validées par le critère du modèle.*

Dans le régime stable, P5-B passe de 114,55 unités sans réinvestissement à 161,08 avec les deux canaux, soit +46,53 unités (IC apparié à 95 % : [43,23 ; 49,84]). Le réemploi des observations libérées à lui seul apporte +45,69 unités [42,28 ; 49,10] ; le réinvestissement des gains seul apporte +43,11 [39,99 ; 46,22]. Ces contributions ne sont pas additives : les politiques se partagent les mêmes opportunités et atteignent le plafond de dix problèmes par an. Le stock actif passe de 58,83 à 95,92 capacités candidates ; le nombre cumulé de validations de 98,58 à 158,58. P5-B à deux canaux mobilise en moyenne 2 021 observations opérationnelles contre 4 503 pour P4R. Ce mécanisme est donc capable de valoriser des ressources libérées dans un contexte où elles peuvent être réaffectées.

L’avantage spécifique de l’actualisation continue de la covariance sur sa version initiale est distinct : P5-B moins P5-A vaut +0,88 unité en régime stable (IC [−2,67 ; 4,43]), +3,93 après rupture [1,19 ; 6,67], et −3,72 sans structure forte [−6,36 ; −1,08]. Le méta-apprentissage initial suffit souvent à exploiter une structure stable ; son actualisation est utile surtout pour se réadapter. La variante prudente à double audit perd de la valeur lorsque l’information nécessaire pour choisir une méthode coûte trop cher. La conservation de la stratégie de P4R n’assure pas une non-régression économique lorsque des frais d’évaluation ont déjà été engagés.

### 11.7. Comparaison stratégique avec les références sans MTI : S10b

Afin de ne pas limiter le test à des architectures organisées, les problèmes de S9 ont été régénérés à partir des mêmes graines et des mêmes innovations de bruit. Quatre nouveaux algorithmes ont été exécutés. P0 connaît exactement les huit effets directs et effectue une recherche locale par changement successif d’une décision ; P1 conserve cette possibilité et peut recourir à un optimiseur bayésien individuel qui apprend les 28 interactions à partir d’un a priori générique. Ce privilège de connaissance directe et l’absence de coût de calibration collective sont volontairement favorables aux références sans MTI. P3C ajoute un moteur à mémoire collective et observations passives ; P4 ajoute le moteur à choix actif des observations ; P4R conserve le même portefeuille et bénéficie d’une règle de réinvestissement renforcée dans le scénario central. P5 sans MIN ajoute les méthodes de covariance complète et de mélange du banc S9. P5 conserve l’ensemble de ces méthodes et peut solliciter une information experte complémentaire.

Les portefeuilles sont additifs. Deux essais d’audit de 32 observations sont payés chaque année ; l’incumbent et un challenger sont comparés sur un problème réservé (P0 utilise les deux problèmes). Le score de choix exploite les audits des cinq dernières années : 1,2 × qualité moyenne/100 + 0,85 × fréquence de franchissement de Q ≥ 99 − coût des observations. Le challenger n’est adopté que s’il dispose d’au moins deux évaluations et d’un avantage estimé supérieur à 0,05. Ce dispositif conserve les méthodes antérieures, mais ne garantit ni un choix optimal ni une absence de pertes. Les architectures P0 à P4 peuvent elles aussi acquérir, valider, réutiliser et combiner des capacités ; le test est une approximation favorable de leur faculté d’innovation. Une part plus importante des gains de P4R/P5 est réinvestie dans le scénario central ; le scénario à réinvestissement égal contrôle cette différence.

Le MIN est représenté uniquement par un accès à six coefficients supplémentaires bruités (écart-type 0,25), avec disponibilité de 10 % en central, 2 % ou 25 % en sensibilité, et coût unitaire 0,35. Lorsqu’une information est disponible sur l’audit réservé, P5 évalue la variante experte face à P5-B à la place du challenger ordinaire. Le recours opérationnel est réservé aux situations où P5-B est l’incumbent et où au moins deux audits récents permettent d’estimer une valeur marginale supérieure au coût + 0,05. Ce modèle d’accès à l’information ne reproduit ni la créativité, ni les relations professionnelles, ni les missions réelles du MIN. La comparaison avec P5 sans MIN inclut les coûts et la modification des audits.

*Tableau 52 — Bilan économique à vingt ans, S10b, structures apparentées, scénario central.*

| Architecture | Valeur brute | Économies de réemploi | Coûts simulés | Valeur nette |
| --- | --- | --- | --- | --- |
| P0 | 226,23 | 15,88 | 195,83 | 46,29 |
| P1 | 252,61 | 22,39 | 201,91 | 73,09 |
| P3C | 245,01 | 19,19 | 213,58 | 50,62 |
| P4 | 243,58 | 18,54 | 215,48 | 46,64 |
| P4R | 259,76 | 20,52 | 232,88 | 47,39 |
| P5 sans MIN | 311,49 | 33,89 | 188,66 | 156,72 |
| P5 | 311,42 | 33,87 | 190,01 | 155,28 |

Dans ce contexte, P5 produit un supplément net de 109,00 unités sur P0 (+235,5 %), de 82,19 sur P1 (+112,5 %) et de 107,89 sur P4R (+227,7 %). Les pourcentages utilisent comme dénominateur la valeur nette du périmètre simulé du comparateur ; ils ne concernent pas l’économie territoriale totale. P1 est plus performant que certaines architectures partielles dans ce modèle, notamment parce que son optimiseur bénéficie de la connaissance des effets directs sans coût d’infrastructure collective. La possibilité de recourir à cette méthode est conservée dans les portefeuilles supérieurs, mais la calibration et les erreurs de sélection peuvent coûter davantage que la valeur produite. Le résultat ne signifie donc pas que chaque étape de construction de MTI est rentable indépendamment des autres.

*Tableau 53 — Patrimoine, qualité et productivité à vingt ans, S10b, structures apparentées.*

| Architecture | Validations cumulées | Stock actif | Stock niveau 2 | Qualité¹ (%) | Coût direct² | Valid. / 100 obs. |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | 75,8 | 46,4 | 10,3 | 96,50 | 1,78 | 1,86 |
| P1 | 110,3 | 69,6 | 14,6 | 98,32 | 1,19 | 2,78 |
| P3C | 97,5 | 61,6 | 13,2 | 96,72 | 1,30 | 2,59 |
| P4 | 93,3 | 58,1 | 12,5 | 96,64 | 1,38 | 2,45 |
| P4R | 105,8 | 67,0 | 13,0 | 96,84 | 1,36 | 2,46 |
| P5 sans MIN | 155,7 | 94,8 | 16,8 | 99,02 | 0,51 | 7,98 |
| P5 | 155,6 | 94,7 | 16,7 | 99,02 | 0,51 | 7,99 |

*¹ Moyenne pondérée par le nombre de problèmes opérationnels traités. ² Moyenne, sur les mondes, du rapport acquisition et validation / nombre de validations (hors coûts d’audit, calibration, maintenance et structure). La productivité est la moyenne des rapports par monde, non le rapport des moyennes. Les niveaux de prérequis sont hypothétiques et ne mesurent pas la difficulté algorithmique intrinsèque.*

P5 dispose de 94,71 capacités actives contre 69,58 pour P1 et 66,96 pour P4R. Il traite 189,79 problèmes opérationnels contre 140,58 pour P1 et 160,29 pour P4R ; son budget d’observations opérationnelles cumulé est de 2 038 contre 3 965 et 4 299. Le coût direct par validation est de 0,51 unité contre 1,19 et 1,36. Le nombre de capacités actives de niveau 2 augmente plus modestement (16,71 contre 14,62 et 12,96). Le niveau maximal est identique dans ce graphe restreint : la divergence de la complexité maximale maîtrisable n’est donc pas démontrée. La marge attendue d’une année de réemploi du stock final est de 5,53 unités pour P5, contre 4,65 pour P1 et 4,19 pour P4R ; elle est informative mais n’est pas ajoutée au bilan.

![Figure 22](figures/figure-385-FR.png)

*Figure 22 — Valeur nette cumulée sur vingt ans pour les principales architectures (S10b, scénario central, 24 mondes par régime). Les coûts de recherche et de lancement sont déduits dès leur engagement ; les courbes ne sont pas des trajectoires de PIB.*

*Tableau 54 — Écarts nets appariés P5 moins le comparateur, S10b, scénario central.*

| Régime | Comparateur | Écart net | IC 95 % (24 mondes) |
| --- | --- | --- | --- |
| Apparentées | P0 | +109,00 | [+101,41 ; +116,58] |
| Apparentées | P1 | +82,19 | [+74,55 ; +89,84] |
| Apparentées | P4R | +107,89 | [+99,65 ; +116,13] |
| Apparentées | P5 sans MIN | −1,44 | [−1,65 ; −1,22] |
| Rupture | P0 | +51,38 | [+45,90 ; +56,86] |
| Rupture | P1 | +21,45 | [+15,78 ; +27,13] |
| Rupture | P4R | +46,25 | [+40,35 ; +52,15] |
| Rupture | P5 sans MIN | −1,29 | [−1,53 ; −1,06] |
| Faible structure | P0 | −32,12 | [−36,91 ; −27,32] |
| Faible structure | P1 | −54,48 | [−58,38 ; −50,58] |
| Faible structure | P4R | −30,20 | [−34,45 ; −25,94] |
| Faible structure | P5 sans MIN | −1,50 | [−1,91 ; −1,10] |

Après rupture, P5 conserve un avantage sur P1 (+21,45 unités, IC [15,78 ; 27,13]). Sans structure commune forte, P5 produit 13,10 unités, contre 45,21 pour P0, 67,57 pour P1 et 43,29 pour P4R : la méthode collective enrichie couvre ses coûts simulés mais produit une valeur nette inférieure de 80,6 % à P1 et de 69,8 % à P4R. Ces résultats négatifs sont conservés. Les intervalles t appariés sont calculés sur les 24 mondes de chaque régime, sans correction de multiplicité ; ils ne représentent pas l’incertitude sur la structure du modèle, les prix, les coûts ou la demande réelle. Les comparaisons portent sur des approximations algorithmiques, non sur des équipes réelles.

### 11.8. Analyse de sensibilité, coûts et valeur résiduelle

*Tableau 55 — Décomposition des coûts cumulés, S10b, structures apparentées.*

| Poste | P1 | P4R | P5 sans MIN | P5 |
| --- | --- | --- | --- | --- |
| Acquisition et validation | 130,63 | 142,77 | 79,98 | 79,94 |
| Audits de sélection | 38,93 | 38,93 | 38,93 | 38,93 |
| Maintenance du stock | 28,75 | 26,69 | 43,25 | 43,24 |
| Calibration annuelle | 0,00 | 3,11 | 3,11 | 3,11 |
| Calibration initiale | 0,00 | 16,38 | 16,38 | 16,38 |
| Coûts fixes | 3,60 | 5,00 | 7,00 | 7,60 |
| Expertise (MIN) | 0,00 | 0,00 | 0,00 | 0,80 |
| Total des coûts simulés | 201,91 | 232,88 | 188,66 | 190,01 |

![Figure 23](figures/figure-391-FR.png)

*Figure 23 — Sensibilité de l’écart de valeur nette P5 − P1 aux hypothèses économiques (S10b). Les couleurs indiquent le signe et l’ampleur de l’écart dans le périmètre synthétique ; huit des onze scénarios sont représentés.*

À réinvestissement identique, l’avantage de P5 sur P1 reste de 80,93 unités dans le régime apparenté. Sans réinvestissement, il est de 43,43. Lorsque les observations sont quatre fois moins coûteuses, le gain tombe à 20,53 en contexte stable et devient négatif après rupture (−4,63). Si les coûts de validation et de maintenance augmentent simultanément, les gains stables diminuent à 40,36. Sans retour de réemploi, P5 conserve un gain stable de 54,39 grâce aux décisions et à la moindre dépense d’observations. Ces résultats montrent que la rentabilité dépend de la valeur des nouvelles opportunités, des coûts de résolution et de validation, ainsi que de la transférabilité, et non de la seule qualité des solutions. Les onze scénarios de S10b ne constituent pas un plan factoriel exhaustif ; les interactions entre paramètres restent à explorer.

Le proxy du MIN apporte un écart net négatif de −1,44 unité face à P5 sans MIN dans le contexte stable, de −1,29 après rupture et de −1,50 sans structure forte. Le scénario de disponibilité à 25 % augmente les dépenses d’audit et d’expertise, sans démontrer ici leur rentabilité. Le modèle ne représente cependant que six mesures de coefficients, alors que le banc de recombinaison de la section 10 portait sur une autre forme d’accès à l’information. Aucune conclusion générale de non-utilité du MIN n’en découle. Le résultat renforce le principe d’une activation sélective et d’une structure à coûts fixes limités. Dans le régime apparenté, l’ajout du proxy MIN réduit la valeur brute de 0,07 unité et les économies de réemploi de 0,02, tout en accroissant les coûts totaux de 1,34 unité. Les consultations coûtent 0,80 unité et le supplément fixe 0,60 ; de faibles réductions d’autres dépenses compensent partiellement ces postes. Sur 2,29 consultations en moyenne, 2,21 servent aux audits et seulement 0,08 à l’exploitation. Certaines consultations remplacent un audit comparatif ordinaire : le coût d’opportunité n’est pas isolé causalement. L’échec économique tient donc à la faiblesse du bénéfice informationnel de ce proxy et aux coûts de sélection, et pas uniquement au tarif des consultations.

### 11.9. Portée du couplage économique

S10 relie, dans un même rejeu, la qualité calculée dans un jeu, la sélection des budgets d’observation, la validation de capacités, l’ouverture d’opportunités conditionnées par des prérequis, les retours économiques et le réinvestissement. Il apporte une démonstration conditionnelle de la possibilité d’une divergence économique durable. Il ne réalise pas encore une boucle entièrement endogène de création de nouveaux jeux : les problèmes opérationnels sont générés à l’avance et ne réentraînent pas les covariances ; la mise à jour des méthodes reste alimentée par les jeux de calibration exogènes de S9. L’augmentation de la qualité normalisée est traduite en valeur économique par une fonction hypothétique. La validation voit l’optimum synthétique après résolution, et une capacité candidate peut être réutilisée par hypothèse ; une validation indépendante de sa généralisation et de son coût réel reste nécessaire. Le modèle ne calcule pas une trajectoire macroéconomique optimale comme le banc S5, et les niveaux de prérequis ne sont pas de nouveaux jeux de dimension croissante.

Il faut donc distinguer : (i) la performance cognitive effectivement calculée, (ii) le mécanisme de réallocation testé par simulation économique, (iii) la rentabilité réelle d’un déploiement, qui n’est pas démontrée. Le gain de P5 sur P4R dans les contextes apparentés est substantiel dans ce modèle, mais le gain propre de l’actualisation continue sur une bonne méthode initiale est faible en contexte stable ; la supériorité n’est ni automatique ni générale. Le système devrait pouvoir renoncer à un module ou à une méthode lorsqu’il n’en attend pas un bénéfice net. Les résultats S10 ne doivent pas être additionnés aux résultats des autres bancs.

### 11.9.1. Attribution comptable et conditionnalité du transfert

*Tableau 56 — Décomposition comptable du gain net, S10b, régime apparenté.*

| Poste | Contribution (unités) |
| --- | --- |
| Valeur brute supplémentaire | +51,73 |
| Économies de réemploi | +13,38 |
| Économies d’acquisition et de validation | +62,78 |
| Surcoût de maintenance | −16,56 |
| Surcoût fixe | −2,00 |
| Autres coûts | −0,00 |
| Écart net P5 sans MIN − P4R | +109,33 |

L’économie d’acquisition et de validation (62,78 unités) excède l’augmentation brute de valeur (51,73). Le réemploi contribue également au gain. Cette décomposition n’isole pas causalement les fonctions de compilation, de transfert et de méta-apprentissage. L’écart non significatif de −0,8 % entre P5 et P4R dans le graphe élargi (S3) demeure un résultat distinct et valide. Les gains de S10 dépendent de la qualité des structures apprises et des hypothèses économiques. La rentabilité du transfert testé ne doit pas être confondue avec celle de l’ensemble des modules de MTI.

### 11.10. Apprendre à sélectionner les méthodes de production d’intelligence

Dans S10, les mondes étaient principalement caractérisés par un régime de transférabilité homogène. Un territoire réel rencontre simultanément des problèmes apparentés, des problèmes nouveaux et des ruptures. Une architecture cumulative doit donc conserver les méthodes des niveaux précédents et savoir activer les fonctions supplémentaires à bon escient. Le banc S11 pose cette question en deux étapes : un pilote exploratoire à quatre observations (S11a), puis un test sur de nouvelles graines (S11b), qui met les mêmes informations directes à la disposition des méthodes enrichies et de la référence individuelle. Le second test a été défini après examen du pilote ; son échantillon de test est distinct. Aucun type latent n’est communiqué au sélecteur. Les deux tests n’incluent pas le MIN et ne représentent que les fonctions cognitives étudiées de P4R et de P5. Ils ne constituent pas une nouvelle comparaison de toutes les architectures P0 à P5.

### 11.10.1. Problèmes mixtes et premier test de sélection

Le générateur reprend les huit décisions binaires, les 28 interactions et les 256 stratégies du banc S9. Quatre familles sont connues ; les structures apparentées reposent sur six facteurs latents. Les paramètres des structures sont estimés à partir de 320 jeux de calibration comportant chacun 128 observations bruitées, soit 40 960 observations. Dans chaque monde, la probabilité initiale d’un problème apparenté est de 20 %, 50 % ou 80 %. Dans la moitié des mondes, 45 % des tirages apparentés adoptent une autre structure à partir de l’année 11 ; les autres problèmes sont non structurés. Les types ne sont utilisés qu’après résolution pour l’évaluation. Chaque monde contient 200 jeux répartis sur vingt ans. Le protocole S11a comprend 2 400 jeux d’entraînement du sélecteur, 1 600 de validation, puis 14 400 jeux de test répartis entre 72 mondes distincts (24 par probabilité initiale).

S11a observe quatre stratégies communes et estime, à partir de la vraisemblance prédictive, le gain attendu d’une méthode de transfert. La méthode individuelle bénéficie comme dans S10 de la connaissance des huit effets directs, tandis que les moteurs à covariance diagonale ou complète n’exploitent pas cette information pour conditionner leurs a priori. Le sélecteur est entraîné sur le gain de qualité et le coût ; il ne connaît pas la véritable catégorie du problème. La référence P1 choisit le budget sur validation. P4R conserve la méthode de P1 ou ajoute la méthode diagonale ; P5 peut y substituer le transfert par covariance complète. Le prix initial central est 0,04 unité, avec trois prix en sensibilité. Les coûts d’entraînement du sélecteur sont supposés déjà financés dans ce pilote, mais la calibration collective et le fonctionnement restent imputés.

*Tableau 57 — Valeur nette cumulée sur vingt ans, S11a, pilote exploratoire.*

| Probabilité initiale apparentée | P1 | P4R | P5 systématique | P5 sélectif |
| --- | --- | --- | --- | --- |
| 20% | 115,21 | 94,21 | 103,64 | 103,51 |
| 50% | 119,50 | 98,44 | 144,37 | 137,80 |
| 80% | 121,76 | 100,62 | 180,63 | 163,02 |

Le sélecteur simple ne domine ni le transfert systématique ni P1 dans tous les mondes. À 20 % de probabilité initiale de contexte apparenté, P5 sélectif reste inférieur à P1 (103,51 contre 115,21). En outre, conserver une stratégie de P1 sans exploiter ses informations dans les stratégies enrichies ne garantit pas une comparaison optimale. Ces observations motivent la seconde expérience, et non une modification a posteriori des résultats du premier test.

### 11.10.2. Conditionnement sur le contexte commun et sélection sur validation

Dans S11b, les huit effets directs sont observés par toutes les méthodes, exactement dans le cas central, avec un bruit normal d’écart-type 0,35 dans le cas de sensibilité. Leur coût, commun aux architectures, est supposé nul. P1 utilise un a priori générique sur les 28 interactions. Les moteurs enrichis conditionnent leurs distributions estimées, diagonale ou complète, sur ces informations : avec un vecteur de mesures directes z, une moyenne m, une covariance C, une matrice de sélection H et une covariance de bruit R, la moyenne conditionnelle vaut m + C Hᵀ(H C Hᵀ + R)⁻¹(z − Hm) ; la covariance est réduite de C Hᵀ(H C Hᵀ + R)⁻¹ H C. La méthode complète non conditionnée est conservée en ablation. Les quatre premières observations sont communes et incluses dans les budgets {4, 8, 16, 32}. Les suivantes maximisent la variance prédictive parmi un ensemble de douze stratégies candidates. La meilleure stratégie prédite est évaluée sur la fonction objectif synthétique ; le véritable optimum sert seulement à l’évaluation.

Un sélecteur par régression d’arbres à gradient (HistGradientBoosting) apprend, sur 2 400 problèmes distincts, l’espérance d’un score associant qualité et probabilité d’atteindre Q ≥ 99 %. Il utilise uniquement des descripteurs observables : famille, effets directs, vraisemblances des quatre observations, rapports de vraisemblance et incertitude a posteriori. Aucun type latent ne lui est donné. Le score proxy est 1,2Q/100 + 0,85 × 1(Q ≥ 99 %) − cb, où c est le prix d’une observation et b le budget. P1 peut sélectionner son budget à partir de ses propres descripteurs. P4R préserve la politique P1 validée et peut activer une méthode diagonale conditionnée ; P5 sélectif préserve la politique P4R et peut activer une méthode complète conditionnée. Sur 1 600 problèmes de validation, les marges de substitution sont choisies parmi 0 ; 0,03 ; 0,08 ; 0,15 ; 0,30 ; et l’infini (désactivation). Le coût variable de sélection est intégré. Les méthodes et seuils sont ensuite figés, avec des configurations validées à différents prix. La variante P5 systématique utilise toujours la covariance complète conditionnée, avec un budget validé dépendant du prix ; l’ablation non conditionnée ignore les effets directs.

Le test utilise 72 nouveaux mondes indépendants du pilote, soit 14 400 nouveaux jeux latents, évalués sous deux précisions des effets directs. Les deux mesures de précision réutilisent les mêmes problèmes : 28 800 lignes problème-contexte ne sont donc pas 28 800 jeux indépendants. Les 14 400 jeux latents sont également réutilisés sous les différentes politiques. Les régressions et les covariances ne sont pas mises à jour à partir des capacités validées dans ce banc. Il s’agit d’une sélection endogène de la méthode, pas encore d’une boucle endogène de réentraînement du sélecteur.

### 11.10.3. Détection des structures et conséquences des erreurs

*Tableau 58 — Activation de la méthode complète et erreurs du sélecteur, S11b.*

| Type latent | Jeux | Activation, exact | Gain proxy négatif¹ | Activation, bruit | Gain proxy négatif¹ |
| --- | --- | --- | --- | --- | --- |
| Sans structure commune forte | 7150 | 4,0 % | 57,8 % | 6,3 % | 61,6 % |
| Apparentée | 6463 | 97,5 % | 9,5 % | 90,4 % | 10,8 % |
| Structure modifiée | 787 | 2,0 % | 56,2 % | 5,2 % | 61,0 % |

*¹ Part des activations du moteur complet dont le gain proxy réalisé, avant frais de routage, est négatif face à la stratégie de repli. Les taux portent sur tous les problèmes de test et non uniquement les opportunités exploitées. Le prix initial est 0,04 et décroît selon la règle économique ; les taux agrègent les trois proportions et les vingt années. Le type latent est utilisé exclusivement pour cette analyse a posteriori.*

![Figure 24](figures/figure-415-FR.png)

*Figure 24 — Taux d’activation de la méthode complète selon le véritable type de contexte, connu uniquement de l’évaluateur synthétique. Résultats agrégés des 72 mondes, prix initial 0,04.*

Lorsque les effets directs sont exacts, le moteur complet est activé dans 97,48 % des problèmes apparentés, contre 4,01 % des problèmes sans structure commune forte et 2,03 % des problèmes de structure modifiée. Avec un bruit de 0,35, les taux sont respectivement de 90,41 %, 6,29 % et 5,21 %. Cette discrimination est obtenue sans étiquette de contexte lors de l’apprentissage du sélecteur ou de l’exploitation. Elle bénéficie néanmoins de la structure de faible rang des jeux et de l’hypothèse favorable sur les informations directes. De plus, 9,5 % des activations dans les contextes apparentés ont un gain proxy réalisé négatif même avec des effets directs exacts ; la classification du contexte ne garantit pas la rentabilité d’une décision individuelle. Les erreurs d’activation des contextes non apparentés restent coûteuses. L’identification de structures transférables est donc possible dans ce modèle, mais sa généralisation aux problèmes territoriaux réels n’est pas établie.

### 11.10.4. Rejeu économique dans un monde hétérogène

Les règles de valeur et de stock restent proches de S10 : dix opportunités par an, valeur potentielle lognormale (paramètres logarithmiques 0 et 0,35), trois niveaux de prérequis, validation d’une capacité candidate si Q ≥ 99 %, attrition de 6 %, réemploi annuel de 35 %, coûts de validation et de maintenance. La qualité normalisée est traduite en valeur brute par la même fonction hypothétique. La rupture modifie les nouveaux problèmes, sans retrait supplémentaire du stock. Les politiques disposent de 192 observations de base par an, avec une hausse de 2,5 % par an et une baisse du coût unitaire de 3 % par an. Toutes peuvent affecter 50 % du résultat net positif précédent à un maximum de 128 observations supplémentaires. Les ressources d’observation libérées peuvent automatiquement servir à traiter d’autres opportunités. La variante sans réinvestissement désactive uniquement le financement par gains antérieurs. Aucun pilote gratuit n’est utilisé : il faut réserver 32 observations avant de commencer un problème, et le budget effectivement consommé, pilote inclus, est facturé. Le stock, les retours de réemploi et les niveaux restent des hypothèses et non des mesures réelles de capacité.

S11b distingue le coût de calibration collective (40 960 observations au prix virtuel égal à 1 % du prix opérationnel initial) et le coût d’entraînement/validation de chaque branche optionnelle (4 000 problèmes × 28 observations supplémentaires, les quatre premières étant communes). P1 dispose d’une méthode générique de sélection budgétaire supposée déjà financée. La fraction du coût supplémentaire du sélecteur imputée au territoire vaut 0 %, 10 % ou 100 %, l’hypothèse centrale de 10 % représentant une mutualisation supposée. La calibration collective elle-même est toujours facturée. Le routage coûte 0,02 ou 0,04 unité par problème lorsque les étages supplémentaires sont activables ; les frais fixes restent dus. Au prix initial de 0,04, le coût de lancement de P5 sélectif est de 25,344 unités à 10 % et de 105,984 unités à 100 %. La baisse du coût de calcul et la mutualisation peuvent donc être déterminantes. Le choix du sélecteur repose sur un score local et non une optimisation parfaite de la trajectoire.

*Tableau 59 — Valeur nette cumulée à vingt ans dans les mondes mixtes, S11b.*

| Probabilité initiale apparentée | P1 | P4R | P5 non conditionné | P5 systématique | P5 sélectif |
| --- | --- | --- | --- | --- | --- |
| 20% | 96,32 | 98,00 | 104,31 | 133,03 | 115,04 |
| 50% | 95,01 | 100,88 | 136,74 | 163,38 | 148,31 |
| 80% | 98,24 | 92,04 | 168,12 | 188,51 | 177,91 |

Cas central : effets directs exacts, prix initial 0,04, 10 % du coût supplémentaire d’entraînement du sélecteur imputé, 24 mondes par proportion. Les unités sont synthétiques. Avec 50 % de probabilité initiale de contexte apparenté, P5 sélectif produit 148,31 unités contre 95,01 pour P1, soit +53,30 [47,33 ; 59,27] (IC apparié à 95 %). P5 systématique atteint 163,38 ; le gain de sélection sur lui est négatif : −15,07 [−17,53 ; −12,61]. Avec 20 %, P5 sélectif dépasse P1 de 18,72 [12,73 ; 24,70] ; avec 80 %, de 79,67 [73,97 ; 85,38]. Ces écarts ne sont pas directement comparables à S10 : les mondes sont mixtes, la méthode P1 est différente, les budgets peuvent dépendre du contexte et les coûts d’audit sont modifiés.

*Tableau 60 — Décomposition du bilan et des capacités, S11b, probabilité initiale apparentée de 50 %.*

| Indicateur | P1 | P4R | P5 systématique | P5 sélectif |
| --- | --- | --- | --- | --- |
| Valeur brute | 243,99 | 251,75 | 268,61 | 283,17 |
| Économies de réemploi | 19,74 | 16,01 | 21,00 | 23,85 |
| Acquisition et validation | 139,54 | 117,90 | 70,83 | 87,65 |
| Maintenance | 25,57 | 20,84 | 27,53 | 31,07 |
| Frais fixes | 3,60 | 5,00 | 7,00 | 7,00 |
| Sélection | 0,00 | 2,28 | 0,00 | 7,65 |
| Lancement et entraînement | 0,00 | 20,86 | 20,86 | 25,34 |
| Coûts totaux | 168,71 | 166,88 | 126,23 | 158,71 |
| Valeur nette | 95,01 | 100,88 | 163,38 | 148,31 |
| Problèmes traités | 161,71 | 183,75 | 192,25 | 191,21 |
| Observations | 4 441 | 3 650 | 1 778 | 2 490 |
| Qualité moyenne (%) | 96,10 | 93,25 | 91,67 | 95,63 |
| Validations cumulées | 116,67 | 100,71 | 97,71 | 124,21 |
| Stock actif final | 79,38 | 69,71 | 58,33 | 78,67 |

La méthode systématique minimise les observations (1 778 contre 2 490 pour la sélective et 4 441 pour P1), mais sa qualité moyenne est inférieure (91,67 % contre 95,63 % pour la sélective et 96,10 % pour P1), tout comme son stock final (58,33 contre 78,67 et 79,38). Le sélecteur traite davantage de problèmes que P1 pour un coût d’acquisition inférieur ; il préserve mieux la qualité et les capacités que le transfert systématique, sans maximiser la valeur nette du scénario central. Ce compromis dépend de la fonction de valeur choisie. Une contrainte de sûreté ou de qualité minimale, notamment dans l’eau ou l’énergie, peut exclure une politique dont la valeur monétaire moyenne est élevée. Le banc ne teste pas une telle contrainte opérationnelle.

![Figure 25](figures/figure-425-FR.png)

*Figure 25 — A : résultats nets en fonction de la probabilité initiale de contexte apparenté. B : sensibilité du gain P5 sélectif − P1 à la fraction du coût d’entraînement supplémentaire imputée. Effets directs exacts, prix initial 0,04. La calibration collective reste facturée dans les trois hypothèses.*

### 11.10.5. Sensibilité aux prix, à la précision et aux frais de sélection

*Tableau 61 — Sensibilité des écarts nets par rapport à P1, S11b.*

| Hypothèse | 20 % syst. | 20 % sél. | 50 % syst. | 50 % sél. | 80 % syst. | 80 % sél. |
| --- | --- | --- | --- | --- | --- | --- |
| Prix faible : 0,01 | −15,66 | −11,96 | −14,60 | −8,81 | −10,15 | −4,70 |
| Central : 0,04 | +36,71 | +18,72 | +68,37 | +53,30 | +90,28 | +79,67 |
| Prix élevé : 0,08 | +4,80 | +9,25 | +40,53 | +34,27 | +68,85 | +56,42 |
| Entraînement intégral : 0,04 | −3,61 | −61,92 | +28,05 | −27,34 | +49,96 | −0,97 |
| Effets directs bruités : 0,04 | +34,31 | +37,08 | +70,47 | +64,92 | +93,33 | +80,48 |

Les résultats sont très sensibles aux coûts. Lorsque le prix initial tombe à 0,01, P1 domine les deux variantes enrichies dans les trois mondes mixtes à effets directs exacts. Si le coût additionnel d’entraînement est intégralement imputé au territoire, P5 sélectif est inférieur à P1 aux trois probabilités initiales, tandis que P5 systématique reste supérieur pour 50 % et 80 %. Avec des effets directs bruités, le sélecteur conserve un avantage sur P1 dans les trois cas centraux ; à 20 %, il obtient 121,54 unités contre 118,78 pour le transfert systématique, écart de +2,77 [−2,65 ; 8,18], non établi statistiquement. La précision des descripteurs, leur coût de collecte, l’amortissement de l’apprentissage initial et l’évaluation économique du stock conditionnent donc l’intérêt de la sélection. La décision optimale n’est pas toujours d’ajouter un détecteur : celui-ci doit produire assez de valeur pour couvrir ses propres coûts.

### 11.10.6. Attribution expérimentale et portée du résultat

*Tableau 62 — Ablations appariées, S11b, scénario central.*

| Modification | 20 % | 50 % | 80 % |
| --- | --- | --- | --- |
| Conditionnement de la covariance complète | +28,72 | +26,65 | +20,39 |
| Sélection plutôt que transfert systématique | −17,99 | −15,07 | −10,60 |
| Suppression des retours de réemploi | −51,93 | −70,04 | −86,42 |
| Suppression du financement par gains antérieurs | +0,42 | +0,04 | −0,01 |

Le conditionnement de la covariance complète sur les effets directs augmente la valeur nette de 26,65 unités [24,17 ; 29,12] à 50 % par rapport à la variante complète non conditionnée, avec des budgets choisis séparément sur validation. C’est une mesure de la valeur du contexte dans ce moteur, non celle d’un compilateur symbolique complet. La suppression des retours de réemploi coûte 70,04 unités [66,26 ; 73,82] dans le même scénario : cette forte contribution dépend directement de l’hypothèse de valeur récurrente du stock. La suppression du financement des observations par les gains antérieurs a ici un effet quasi nul (+0,04 unité, IC [−0,11 ; 0,19]), car les politiques utilisent déjà les ressources libérées et approchent le plafond d’opportunités. Contrairement à S10a, ce banc ne sépare pas un canal de réallocation planifiée des observations économisées : il est automatique. Ces résultats ne sont pas additifs et ne démontrent ni la supériorité générale de la sélection ni la valeur réelle d’un compilateur de connaissances.

S11a compte 1 512 trajectoires et 30 240 relevés annuels ; S11b, 9 072 trajectoires et 181 440 relevés annuels. Ces 211 680 relevés proviennent de deux ensembles de 72 mondes indépendants, réutilisés sous des politiques et paramètres différents ; ils ne constituent pas des observations indépendantes. Les intervalles t sont appariés par monde sur 24 mondes par condition, sans correction de multiplicité, et ne couvrent pas les incertitudes de spécification du modèle. La détection repose sur des structures synthétiques de faible rang, l’existence de descripteurs informatifs et des effets directs observables. Le coût réel de collecte de ces descripteurs, l’évaluation de la généralisation des capacités et la mesure des gains économiques restent à établir. S11 montre la possibilité d’un routage cognitif adaptatif et l’importance de préserver les méthodes validées, mais la sélection ne dispense pas de choisir le bon objectif, de contrôler le coût de l’information et d’autoriser le retrait des modules insuffisamment rentables.

## 12. Réplications indépendantes et organisation de l’intelligence à puissance cognitive comparable

Les bancs précédents isolent des mécanismes de maîtrise, de production de capacités et de transfert. Deux objections doivent être traitées explicitement : un faible nombre de mondes indépendants peut rendre les estimations instables ; une référence conventionnelle peut déjà être performante, apprendre intensivement et coordonner ses propres investissements. Cette section distingue la robustesse statistique des mécanismes étudiés dans S9–S11 et un nouveau test S12 de la valeur propre de l’organisation du partage. Elle est indispensable à l’interprétation du bilan général. Les résultats négatifs font partie des résultats principaux.

### 12.1. Plan de réplication et unités statistiques

Une simulation de Monte-Carlo tire des mondes latents, c’est-à-dire des paramètres et des histoires de problèmes. L’apprentissage, l’optimisation et la comptabilité sont ensuite exécutés conditionnellement à chaque monde. Appairer les architectures sur les mêmes tirages réduit le bruit des contrastes, mais ne multiplie pas le nombre de mondes indépendants. Les séries nouvelles sont distinctes des mondes opérationnels initiaux ; l’initialisation cognitive et certains ensembles d’entraînement et de validation historiques sont conservés. Leur indépendance est donc conditionnelle à ces générateurs et à ces patrimoines initiaux. Les nouveaux calculs ne constituent pas une validation externe ni une reproduction par une équipe indépendante.

| Banc | Échantillon initial | Nouvel échantillon de test | Volume calculé et portée |
| --- | --- | --- | --- |
| S9 complet | 24 mondes × 3 régimes | 80 × 3 = 240 mondes de 20 ans | 1 843 200 évaluations méthode-budget ; 921 600 pour les 4 méthodes historiques. |
| S9 ciblé | — | 800 × 3 = 2 400 histoires de calibration | 38 400 évaluations ; un jeu opérationnel par histoire, pas de trajectoire complète. |
| S10a | 72 mondes de S9 | Les mêmes 240 mondes que S9 complet | 33 600 relevés annuels, 7 variantes, scénario central. |
| S10b | 72 mondes de S9 | Les mêmes 240 mondes que S9 complet | 67 200 relevés annuels, 7 architectures et 2 scénarios. |
| S11b complet | 24 × 3 proportions = 72 | 80 × 3 = 240 nouveaux mondes | 67 200 relevés annuels ; 2 précisions sur les mêmes jeux ; central. |
| S11b ciblé | — | 800 × 3 = 2 400 jeux | 4 800 conditions jeu-précision ; aucun rejeu économique. |
| S12 | — | 800 × 5 = 4 000 mondes ; entraînement 400, validation 400 distincts | 20 000 trajectoires de test, 400 000 lignes annuelles ; 40 millions d’acteurs-années dans le test central. |

*Tableau 63 — Volumes effectivement réalisés pour la réplication et le banc organisationnel. Les sensibilités et variantes partagent les mêmes mondes.*

Le plan visait 800 mondes complets par régime pour les bancs historiques. Cette cible n’a pas été atteinte dans les ressources de calcul disponibles : S9, S10 et S11b sont repris sur 80 mondes complets par régime, avec deux contrôles cognitifs ciblés à 800 histoires ou jeux. Le pilote S11a et les autres sensibilités historiques ne sont pas intégralement répliqués. S12 atteint en revanche l’objectif de 4 000 nouveaux mondes. Un lot stable de 20 mondes S9 supplémentaire, non inclus dans le panel équilibré, est conservé dans les données techniques. Les commandes d’extension à 800 mondes complets sont documentées, mais ne sont pas comptabilisées comme exécutées.

Les intervalles de confiance appariés estiment l’incertitude d’échantillonnage conditionnelle au modèle. À variance constante, passer de 24 à 80 mondes multiplie l’erreur-type par √(24/80) ≈ 0,55 ; cette approximation ne garantit pas une précision identique d’un nouveau tirage à l’autre. Les résultats sont présentés avec les effectifs réels. Les contrôles ciblés à 800 ne se substituent pas aux trajectoires complètes, et l’ensemble des résultats n’est pas corrigé pour la multiplicité exploratoire.

### 12.2. Réplication de S9 : productivité et résilience du méta-apprentissage

Le solveur historique est repris sans modification mathématique : huit décisions binaires, 256 configurations, 36 coefficients, échantillonnage actif, covariance diagonale ou complète et quatre checkpoints de 4, 8, 16 et 32 observations. Chaque monde représente vingt ans avec douze jeux opérationnels par an et une calibration annuelle. Le préentraînement est fixé ; les nouvelles graines sont produites par SeedSequence([20261130, 9, régime, lot]). Quatre références supplémentaires permettent le rejeu S10b. Le tenseur de résultats est stocké en simple précision pour limiter sa taille, tandis que les agrégations et les intervalles sont calculés en double précision.

| Budget | Initial P4R | Initial P5-B | 80 mondes P4R | 80 mondes P5-B | 800 ciblés P4R | 800 ciblés P5-B |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 75,49 | 90,80 | 75,81 | 90,99 | 76,40 | 91,04 |
| 8 | 81,08 | 99,36 | 81,43 | 99,33 | 82,41 | 99,29 |
| 16 | 88,35 | 99,60 | 88,54 | 99,58 | 89,23 | 99,50 |
| 32 | 97,94 | 99,76 | 97,87 | 99,75 | 97,78 | 99,71 |

*Tableau 64 — Qualité normalisée Q (%) en régime stable. Les tests ciblés tirent un jeu par histoire et ne constituent pas des trajectoires complètes.*

Dans les trajectoires complètes, P5-B avec huit observations atteint 99,33 % de qualité moyenne, contre 97,87 % pour P4R avec trente-deux observations. Le résultat initial (99,36 % contre 97,94 %) est donc retrouvé. Il s’agit d’un budget inférieur de 75 % aux checkpoints comparés, avec une qualité moyenne supérieure, et non d’une mesure de coût total ni d’une garantie de résolution exacte. Les dépenses de calibration initiale et annuelle restent à comptabiliser. Les contrôles ciblés à 800 histoires donnent 99,29 % contre 97,78 %.

| Années | P4R : Q (%) | P5-B : Q (%) | Écart (points) | IC à 95 % |
| --- | --- | --- | --- | --- |
| 1–5 | 88,53 | 99,58 | +11,05 | [10,74 ; 11,36] |
| 6–10 | 88,78 | 99,57 | +10,79 | [10,49 ; 11,09] |
| 11–15 | 86,39 | 90,10 | +3,71 | [3,25 ; 4,17] |
| 16–20 | 86,91 | 95,25 | +8,33 | [7,93 ; 8,74] |

*Tableau 65 — Rupture structurelle à l’année 11 : réplication sur 80 mondes, 16 observations par jeu.*

Après rupture, l’avantage de P5-B en fin de période est de 8,33 points [7,93 ; 8,74] contre 8,63 [7,86 ; 9,40] dans l’échantillon initial. Le contrôle ciblé à 800 histoires, dont l’année de test est tirée entre 16 et 20 pour le régime de rupture, donne +8,74 [7,85 ; 9,63]. En revanche, la réplication en contexte sans structure commune forte ne démontre toujours pas d’avantage du méta-apprentissage ; les méthodes complètes peuvent dégrader les solutions. On distingue donc une meilleure productivité conditionnelle du transfert, une résilience après rupture et l’absence de preuve de progression continue sur une structure déjà maîtrisée.

![Figure 26](figures/figure-447-FR.png)

*Figure 26 — Réplications S9 et S10b. A : qualité moyenne stable aux quatre budgets ; courbes initiales et nouvelles (80 mondes/régime). B : différences nettes P5−P1 dans le rejeu central, intervalles appariés de la réplication à 95 %. Les mesures cognitives et économiques ne sont pas sur une échelle commune.*

### 12.3. Réplication de S10 : rendement du réinvestissement

Les résultats opérationnels de ces mêmes 240 mondes sont injectés dans le simulateur économique S10. Les coefficients économiques et les règles de sélection ne sont pas réestimés en fonction des résultats. Les différences portent sur les nouveaux tirages économiques, le nombre de mondes, les scénarios répliqués et les quantiles de Student. S10a reprend le scénario central ; S10b reprend le scénario central et le réinvestissement identique. Ce rejeu dépend du banc S9 : il ne constitue pas un échantillon supplémentaire de mondes cognitifs.

| Régime | P1 | P4R | P5 | P5−P1<br>Central (IC95) | P5−P1<br>Taux égal (IC95) |
| --- | --- | --- | --- | --- | --- |
| Structures transférables | 73,69 | 47,53 | 153,39 | +79,70<br>[75,13 ; 84,27] | +78,51<br>[73,91 ; 83,11] |
| Rupture | 60,34 | 36,16 | 88,55 | +28,21<br>[25,02 ; 31,40] | +27,17<br>[24,01 ; 30,33] |
| Faible structure commune | 69,68 | 41,96 | 15,66 | −54,02<br>[-55,93 ; -52,12] | −54,78<br>[-56,68 ; -52,88] |

*Tableau 66 — S10b répliqué : valeurs nettes du périmètre simulé, unités synthétiques sur vingt ans, 80 mondes par régime. Le scénario à taux égal fixe les deux taux de réinvestissement à 0,5 pour toutes les architectures.*

Le sens des trois contrastes est inchangé : dans les régimes apparenté et de rupture, P5 crée davantage de valeur nette que P1 ; dans le régime sans structure commune forte, il en crée moins. Les différences restent proches des valeurs initiales (+82,19, +21,45 et −54,48 unités). Lorsque toutes les architectures réinvestissent selon les mêmes taux, les écarts répliqués sont respectivement +78,51, +27,17 et −54,78. Le résultat favorable ne provient donc pas exclusivement du taux de réinvestissement plus élevé de P5. Il reste conditionnel aux choix de méthodes, aux modèles et aux coûts propres de S10b.

Dans S10a, en contexte stable, le rejeu de P5-B sans réinvestissement donne 113,99 unités nettes et 58,56 capacités candidates actives ; avec les deux canaux, 159,92 unités et 95,59 capacités. Le gain apparié de +45,93 unités [44,50 ; 47,36] confirme le résultat initial (+46,53 [43,23 ; 49,84]). Le réinvestissement des économies seules donne 158,88 ; celui des gains seuls 157,06. Ces effets sont non additifs et plafonnés par les opportunités. La variante à méta-apprentissage initial atteint 160,34 contre 159,92 pour l’actualisation continue : la supériorité de l’actualisation continue en environnement stable n’est pas établie. Ces chiffres ne calibrent ni le prix d’une observation réelle ni la valeur de réutilisation d’une capacité territoriale.

### 12.4. Réplication de S11b : détection des structures et compromis qualité-coût

Le second banc mixte est repris sur 240 nouveaux mondes avec les mêmes jeux d’entraînement et de validation, les mêmes méthodes et critères de sélection ; seuls les jeux de test et tirages économiques changent. Les deux précisions (effets directs exacts ou bruités d’écart-type 0,35) sont appliquées aux mêmes jeux. Les hypothèses centrales — prix initial 0,04 unité et imputation de 10 % du coût supplémentaire d’entraînement — sont conservées. Les contrôles ciblés de 800 jeux par proportion initiale utilisent des graines distinctes et ne simulent pas la trajectoire économique.

| Contexte réel | Initial exact | 80 mondes exact | 800 jeux exact | Initial bruité | 80 mondes bruité | 800 jeux bruité |
| --- | --- | --- | --- | --- | --- | --- |
| Sans structure commune | 4,01 | 3,78 | 2,26 | 6,29 | 6,64 | 6,19 |
| Apparentée | 97,48 | 97,65 | 97,39 | 90,41 | 90,42 | 89,65 |
| Modifiée | 2,03 | 2,20 | 3,76 | 5,21 | 5,01 | 5,26 |

*Tableau 67 — Fréquence d’activation du transfert (%). Le vrai type de contexte n’est utilisé que pour l’évaluation ; agrégation par nombre de jeux.*

| Probabilité initiale apparentée | P1 | P4R | P5 sélectif | P5 systématique | Sélectif − P1<br>IC ajusté |
| --- | --- | --- | --- | --- | --- |
| 20 % | 95,09 | 97,54 | 115,30 | 135,54 | +20,21<br>[16,58 ; 23,84] |
| 50 % | 98,49 | 99,30 | 150,34 | 165,56 | +51,85<br>[47,58 ; 56,12] |
| 80 % | 101,43 | 97,52 | 184,49 | 192,18 | +83,06<br>[78,15 ; 87,97] |

*Tableau 68 — S11b répliqué : net cumulé en unités synthétiques, effets directs exacts. Intervalles de Bonferroni pour six conditions (trois proportions × deux précisions).*

Les taux de reconnaissance sont très proches des valeurs initiales. Dans les trois proportions centrales, le sélecteur conserve un avantage économique sur P1, mais le transfert systématique reste davantage rentable dans les conditions d’effets directs exacts. La qualité moyenne ou le patrimoine de capacités ne suivent pas nécessairement le même classement. Le contrôle ciblé confirme la stabilité de la détection, non sa rentabilité réelle. L’utilisation d’un seuil de qualité, la disponibilité de descripteurs et le prix de leur collecte peuvent inverser les choix. Le coût intégral du préentraînement et les autres prix d’observation ne sont pas retestés ici ; leurs effets exploratoires restent ceux de S11b, section 11.10.

### 12.5. S12 — isoler l’organisation de la circulation des connaissances

Une organisation conventionnelle bien gérée peut utiliser des IA de haut niveau, effectuer un apprentissage intensif, cibler les recherches et réinvestir leurs gains. Lui interdire ces facultés rendrait le contraste stratégique peu informatif. S12 n’attribue donc pas de gain de réussite ou de productivité a priori à P5. Toutes les formes utilisent le même algorithme de recherche active, la même information directe et les mêmes règles d’investissement ; leurs différences résident dans les canaux historiques de connaissances accessibles et les coûts nécessaires pour les exploiter. Ce banc répond à une question distincte de S10 : à moteur d’apprentissage identique, la circulation des connaissances justifie-t-elle un dispositif collectif ? Il ne teste pas l’ensemble de la production de valeur intersectorielle de MTI.

![Figure 27](figures/figure-461-FR.png)

*Figure 27 — Cinq organisations testées dans S12. Représentation conceptuelle de deux filières et de leurs canaux : contacts usuels, réseau renforcé, fédération, catalogue agrégé et index contextuel. Les 100 acteurs et le réseau exact sont définis par le générateur ; ce schéma n’est ni une carte de la Martinique ni le graphe exhaustif simulé.*

| Code | Canal disponible en plus de la mémoire locale | Coût fixe / acteur-an | Consultation / tâche | Publication / observation |
| --- | --- | --- | --- | --- |
| P1 | Un contact professionnel | 0,008 | 0,006 | 0,002 |
| P1R | Six contacts : trois internes et trois externes à la filière | 0,014 | 0,010 | 0,003 |
| P1F | Filière entière + contacts intersectoriels | 0,025 | 0,014 | 0,004 |
| P4R | P1F + catalogue territorial sans classe de contexte | 0,040 | 0,020 | 0,006 |
| P5 | P4R + index territorial de famille et contexte | 0,050 | 0,025 | 0,007 |

*Tableau 69 — S12 : canaux de connaissances et coûts organisationnels hypothétiques. Unités synthétiques ; coûts locaux et coûts de recherche communs non inclus dans ces trois colonnes.*

P1R est une référence conventionnelle renforcée, volontairement exigeante : ses acteurs peuvent apprendre, réinvestir et coopérer avec des partenaires d’autres filières. P1F représente un espace intermédiaire : des communs de filière sans index cognitif territorial unifié. P4R et P5 désignent dans ce banc des variantes d’accès à la mémoire, et non les implémentations complètes des autres bancs. Le modèle autorise le repli local à tous les niveaux ; un module installé peut néanmoins conserver un coût fixe. Le MIN, les graphes de capacités, la production de nouvelles opportunités, les stratégies d’investissement conjointes et les véritables compilateurs LLM ne sont pas implémentés dans S12.

### 12.5.1. Générateur de mondes, opportunités et information

Chaque monde comporte 100 acteurs regroupés en dix filières de dix, douze familles de problèmes, deux contextes et six actions possibles par jeu. Deux opportunités sont tirées pour chaque acteur et chaque année pendant vingt ans. La famille est tirée uniformément dans 65 % des cas, sinon dépend de la filière et du rang de l’opportunité. Les vecteurs de gains latents, globaux ou spécifiques à l’acteur, suivent une loi normale d’écart-type 0,9 ; une perturbation indépendante d’écart-type 0,30 s’ajoute à chaque action. Avec une probabilité p égale à 0, 0,25, 0,50, 0,75 ou 1, le jeu utilise le vecteur global de sa famille et de son contexte ; sinon le vecteur local. La moitié des mondes subissent une rupture à l’année 11, remplaçant les vecteurs latents. Le descripteur de contexte est correct avec une probabilité de 0,85. Le bruit de l’observation est normal d’écart-type 0,40. Les acteurs ne connaissent ni le véritable type de jeu ni p. L’évaluateur connaît les valeurs latentes pour calculer Q.

Les occasions économiques, leurs enjeux observables et les innovations de bruit sont communs aux cinq organisations dans chaque monde. L’enjeu est lognormal (paramètres logarithmiques −0,05 et 0,35). Le ciblage privilégie d’abord la plus forte valeur potentielle observable. Le budget de base est de six observations par acteur-an, augmenté de la même façon selon un progrès annuel de 2,5 %. Le financement additionnel mobilise 50 % du gain positif de l’année précédente, plafonné à trois observations supplémentaires par acteur et par an. Les budgets réalisés peuvent différer car les gains précédents, les arrêts précoces et les coûts varient. Il s’agit de règles communes et non d’une égalisation artificielle des dépenses totales.

### 12.5.2. Mémoire, recherche active et comptabilité

La mémoire est un ensemble de sommes et d’effectifs d’observations indexés par acteur, famille, contexte et action. Les agrégations par filière et territoire sont calculées à partir de ces observations, jamais à partir de la vérité latente. Toutes les architectures emploient un oubli annuel commun de 0,82 et un instantané de la mémoire précédente : le délai de diffusion est d’un an, y compris pour l’inférence locale. Les canaux de P1R incluent des relations intersectorielles. Les moyennes de référence sont régularisées par un effectif initial d’une unité ; le poids a priori est plafonné à trois. À chaque problème, les actions sont explorées selon une borne de confiance supérieure (UCB, estimation courante + 0,8/√(1+n)). Une observation met à jour l’estimation avec un poids de quatre. On explore au maximum cinq actions distinctes ou le budget restant. Après au moins deux observations, l’exploration cesse lorsque la borne inférieure du meilleur choix dépasse les bornes supérieures des alternatives (coefficient de séparation 0,35). La meilleure estimation est retenue. Ces règles ne sont pas des politiques neuronales optimisées.

La qualité q est la part de l’écart entre la pire et la meilleure action obtenue par l’action retenue, comprise entre 0 et 1. La valeur brute est l’enjeu observable multiplié par (0,25 + 0,75q). Le coût d’observation initial est 0,045 unité, avec baisse commune de 3 % par an ; la validation d’une tâche coûte 0,025 et le fonctionnement local 0,025 par acteur-an. Les coûts fixes, de requête et de publication sont indiqués au tableau 69. Une politique de partage active facture la publication des observations même si le canal local est finalement choisi ; les consultations sont facturées quand un canal non local est utilisé. Le net cumulé est la somme non actualisée de la valeur brute moins tous ces coûts. Il n’existe pas de fonction supplémentaire de récompense spécifique à MTI. Il ne s’agit pas de données comptables réelles.

### 12.6. Apprentissage et sélection des politiques avant le test

Trois politiques sont proposées avant le test : 0 (mémoire locale uniquement), 1 (partage adaptatif avec marge de 0,15), 2 (partage adaptatif avec marge nulle). Les deux politiques adaptatives comparent les erreurs quadratiques prédictives accumulées sur des observations payées, avec pénalité de coût et exploration occasionnelle ; elles ne consultent pas les optima synthétiques. Le choix n’est pas optimisé globalement par programmation dynamique. Les 400 mondes d’entraînement sont équilibrés sur les cinq valeurs de p (graines 3 100 000 à 3 100 399). Les deux meilleures politiques par architecture sont retenues, puis évaluées sur 400 autres mondes (3 200 000 à 3 200 399). La politique la plus rentable en moyenne sur ce mélange est figée avant le test sur 4 000 nouveaux mondes (3 300 000 à 3 303 999). Le choix est global et non adapté à la vraie valeur de p, que le décideur ne connaît pas. Les échantillons sont disjoints par leurs graines.

| Architecture | Locale (0) | Adaptative (1) | Adaptative (2) | Politique retenue |
| --- | --- | --- | --- | --- |
| P1 | 3 104,88 | 3 077,77 | 3 077,15 | 0 — locale |
| P1R | 3 092,87 | 3 056,94 | 3 056,03 | 0 — locale |
| P1F | 3 070,85 | 3 017,86 | 3 013,08 | 0 — locale |
| P4R | 3 040,83 | 2 953,00 | 2 943,61 | 0 — locale |
| P5 | 3 020,81 | 2 909,43 | 2 897,00 | 0 — locale |

*Tableau 70 — Valeur nette moyenne sur les 400 mondes de validation, coûts centraux. Politique choisie avant accès aux 4 000 mondes de test.*

Une hypothèse falsifiable de S12 est qu’une architecture de circulation plus intégrée peut produire un gain net par rapport à P1R, à algorithme et règle d’investissement identiques. Le contraste principal est l’écart net apparié P5−P1R pour chacune des cinq proportions. La comparaison à P1F, les qualités, les répétitions potentielles et les quantiles complètent l’analyse. Les tests de coûts et de partage large ont été décidés après le résultat principal et ne sont pas un test préenregistré. Le protocole est explicite et les graines distinctes, mais il n’a pas fait l’objet d’un préenregistrement public indépendant.

### 12.7. Résultat principal sur 4 000 mondes : le partage n’est pas rentable par construction

| p | P1 | P1R | P1F | P4R | P5 | P5−P1R |
| --- | --- | --- | --- | --- | --- | --- |
| 0 % | 3 125,09 | 3 113,08 | 3 091,08 | 3 061,07 | 3 041,06 | −72,02 |
| 25 % | 3 091,61 | 3 079,60 | 3 057,59 | 3 027,57 | 3 007,56 | −72,04 |
| 50 % | 3 083,43 | 3 071,42 | 3 049,42 | 3 019,40 | 2 999,39 | −72,03 |
| 75 % | 3 094,15 | 3 082,15 | 3 060,14 | 3 030,12 | 3 010,10 | −72,05 |
| 100 % | 3 126,13 | 3 114,12 | 3 092,12 | 3 062,10 | 3 042,08 | −72,04 |

*Tableau 71 — S12, test principal. Net cumulé par territoire en unités synthétiques, 800 mondes par régime ; politique locale retenue sur validation pour les cinq organisations.*

Toutes les architectures retiennent la politique locale dans le scénario de coûts centraux. Le gain cognitif du partage est donc nul dans ce test. P5 supporte approximativement 72 unités supplémentaires de coûts fixes par rapport à P1R (100 acteurs × 20 ans × différence de coût fixe 0,036). Les petites différences de trajectoire proviennent aussi des effets des dépenses sur le budget réinvesti. La meilleure valeur nette est obtenue par P1 dans les cinq régimes du test principal. Ce résultat réfute l’idée qu’un dispositif de partage installé est automatiquement rentable. Il ne réfute pas l’existence de politiques de partage plus efficaces que les trois évaluées, ni la valeur de l’intégration intersectorielle absente de ce banc.

### 12.8. Sensibilité exploratoire : activer le partage et réduire ses coûts

Pour distinguer l’absence d’activation du potentiel cognitif des canaux, une quatrième politique est testée après l’expérience principale : recours au canal accessible le plus large s’il dispose d’un volume minimal d’observations, sinon canal local. Les politiques 0 et 2 sont aussi rejouées avec des coûts organisationnels divisés par quatre ; les autres paramètres sont conservés et les décisions sont recalculées. La réduction concerne les trois postes du tableau 69, non les coûts de recherche, de validation ou le fonctionnement local. Elle représente une hypothèse de frugalité et d’automatisation, pas un coût observé. Ces essais utilisent les mêmes 4 000 mondes ; ils ne constituent pas de nouvelles réplications indépendantes.

| p | Coûts centraux Δ | Coûts × 0,25 Δ | IC 95 %<br>Coûts × 0,25 | IC ajusté<br>Coûts × 0,25 | Mondes P5 > P1R |
| --- | --- | --- | --- | --- | --- |
| 0 % | −227,96 | −88,26 | [-89,33 ; -87,19] | [-89,67 ; -86,85] | 0,0 % |
| 25 % | −186,07 | −47,60 | [-48,70 ; -46,50] | [-49,05 ; -46,16] | 0,2 % |
| 50 % | −151,79 | −14,55 | [-15,74 ; -13,37] | [-16,11 ; -12,99] | 18,8 % |
| 75 % | −127,75 | +8,37 | [6,99 ; 9,75] | [6,56 ; 10,18] | 67,5 % |
| 100 % | −105,92 | +29,52 | [27,94 ; 31,09] | [27,44 ; 31,59] | 90,8 % |

*Tableau 72 — Partage large, différences nettes P5−P1R, en unités synthétiques. IC t appariés et correction de Bonferroni pour les cinq régimes ; 800 mondes par ligne.*

![Figure 28](figures/figure-481-FR.png)

*Figure 28 — Effets de la mutualisation et de ses coûts sur la valeur nette. A : écarts P5−P1R du test principal et des deux sensibilités de partage large (IC à 95 %). B : écarts par rapport à P1R et P1F avec partage large et coûts divisés par quatre (IC simultanés par correction de Bonferroni des cinq régimes, pour chaque référence).*

Aux coûts centraux, même le partage large ne rend P5 supérieur à P1R dans aucun régime. Lorsque les coûts sont divisés par quatre, l’écart devient positif à p = 0,75 (+8,37 unités) et p = 1 (+29,52). Ces contrastes restent positifs après correction de Bonferroni ; ils sont cependant issus de sensibilités postérieures au résultat principal. À p = 0,75, P5 reste inférieur à P1F de 1,12 unité en moyenne (l’intervalle ajusté couvre zéro). À p = 1, P5 dépasse P1F de 7,04 unités [5,95 ; 8,13] (IC ajusté [5,61 ; 8,47]). Le partage systématique n’est pas optimisé : il peut être moins performant que la meilleure politique locale ou adaptative, particulièrement lorsque p est faible.

| Indicateur | P1 | P1R | P1F | P4R | P5 |
| --- | --- | --- | --- | --- | --- |
| Tâches traitées | 3 972,0 | 3 972,1 | 3 972,1 | 3 972,1 | 3 972,1 |
| Qualité normalisée Q (%) | 89,79 | 91,68 | 92,63 | 92,59 | 93,67 |
| Observations expérimentales | 11 858 | 11 509 | 11 305 | 11 043 | 11 083 |
| Répétitions potentielles | 6 823 | 3 479 | 1 866 | 551 | 595 |
| Valeur brute | 3 715,16 | 3 771,73 | 3 800,10 | 3 798,78 | 3 831,42 |
| Coût d’observation | 405,41 | 393,54 | 386,47 | 377,14 | 378,56 |
| Validation | 99,30 | 99,30 | 99,30 | 99,30 | 99,30 |
| Fonctionnement local | 50,00 | 50,00 | 50,00 | 50,00 | 50,00 |
| Coût organisationnel fixe | 4,00 | 7,00 | 12,50 | 20,00 | 25,00 |
| Consultations | 2,14 | 7,36 | 12,15 | 19,00 | 23,74 |
| Publication | 5,93 | 8,63 | 11,30 | 16,56 | 19,40 |
| Coût total | 566,78 | 565,83 | 571,73 | 582,00 | 596,00 |
| Valeur nette | 3 148,38 | 3 205,90 | 3 228,38 | 3 216,77 | 3 235,41 |

*Tableau 73 — Mécanismes et bilan dans le régime p = 1, partage large, coûts organisationnels × 0,25. Moyennes sur 800 mondes ; valeurs économiques en unités synthétiques, coûts non arrondis dans les calculs.*

### 12.9. Mécanismes, ampleur économique et distribution des résultats

Dans le scénario p = 1 et coûts réduits, P5 obtient une qualité de 93,67 % contre 91,68 % pour P1R et 92,63 % pour P1F. Il utilise en moyenne 11 083 observations contre 11 509 pour P1R, soit environ 3,7 % de moins. Les répétitions potentielles diminuent de 3 479 à 595 (−82,9 %). Une répétition potentielle désigne une observation de la même clé famille/contexte/action déjà effectuée ailleurs mais non accessible dans le canal sélectionné. Elle ne constitue pas nécessairement un gaspillage : une mesure indépendante est parfois utile et les situations peuvent différer même sous un même descripteur. P4R présente d’ailleurs moins de répétitions potentielles que P5 dans ce cas. Le nombre de clés rencontrées n’est pas un nombre de capacités certifiées.

![Figure 29](figures/figure-487-FR.png)

*Figure 29 — Qualité moyenne et répétitions potentielles dans le test de partage large aux coûts réduits (800 mondes par régime). Les gains de qualité dépendent du degré de structure commune. Les répétitions ne sont pas toutes des dépenses évitables.*

La décomposition comptable précise pourquoi l’écart net est faible malgré une amélioration cognitive : P5 produit +59,68 unités de valeur brute face à P1R, avec −14,98 unités de coût d’observation, +18,00 de coût fixe, +16,38 de consultation et +10,76 de publication. Les coûts totaux augmentent de 30,17 unités, de sorte que le supplément net est +29,52. En valeur absolue, P5 atteint 3 235,41 unités, P1R 3 205,90 et P1F 3 228,38. Les écarts relatifs sont donc de 0,92 % sur P1R et 0,22 % sur P1F. Ces résultats portent sur le périmètre des tâches S12, non sur l’économie du territoire. L’ampleur du gain, et non sa seule significativité, est déterminante pour une décision d’investissement.

À p = 0,75, P5 dépasse P1R dans 67,5 % des mondes, mais P1F dans 49,5 % ; à p = 1, les proportions sont 90,75 % et 72,13 %. Pour P5−P1R à p = 1, les quantiles 5 %, 50 % et 95 % sont −7,54, +29,23 et +65,80 unités. Une différence moyenne positive ne garantit donc pas un gain dans chaque monde. Dans la sensibilité à p = 1, le partage large de P5 (3 235,41) surpasse aussi sa politique adaptative 2 (3 196,61) et locale (3 117,12) ; mais à p = 0,5, la politique locale de P5 (3 074,42) dépasse légèrement le partage large (3 071,94). Les politiques sont des candidats limités et ne démontrent pas le meilleur compromis accessible.

![Figure 30](figures/figure-491-FR.png)

*Figure 30 — Distributions empiriques des écarts nets P5−P1R et P5−P1F à p = 0,75 et p = 1, partage large et coûts × 0,25. La verticale à zéro sépare les mondes favorables et défavorables. Les 800 mondes sont appariés ; les courbes ne sont pas des probabilités calibrées pour la Martinique.*

### 12.10. Ce que S12 apporte — et ce qu’il n’évalue pas

S12 répond à l’objection d’une référence conventionnelle artificiellement faible en égalisant le moteur d’apprentissage, les opportunités, le budget de base, le ciblage et la règle de réinvestissement. P1R et P1F peuvent déjà exploiter des informations extérieures et apprendre à leur échelle. Dans ce périmètre, la supériorité économique générale de P5 n’est pas établie. Les gains conditionnels observés aux faibles coûts ne démontrent pas que ces coûts seront atteints dans la pratique, ni que les structures réellement transférables sont suffisamment fréquentes. Le modèle ne représente ni l’entraînement complet d’IA de pointe, ni un jeu territorial couplé de décisions, ni une gestion optimale de portefeuilles intersectoriels, ni une boucle endogène de recombinaison de capacités. Une organisation conventionnelle encore mieux connectée, un partage pair-à-pair plus frugal ou une fédération améliorée pourraient modifier le classement.

Deux formes d’intelligence collective doivent être distinguées. L’intelligence collective par mutualisation réduit le coût d’apprentissage de problèmes que des acteurs savent déjà traiter, en améliorant la circulation de leurs expériences. L’intelligence collective par intégration vise, en outre, à construire des stratégies et des activités dont la réalisation requiert plusieurs acteurs, des ressources complémentaires et des décisions conjointes. Les bancs de graphes, de trajectoires et de recombinaison (S3 à S7) explorent certaines de ces fonctions, mais S12 n’en propose pas une implémentation intégrée. Le rapprochement des résultats est utile à la conception de MTI ; il ne permet pas de sommer les avantages ni de conclure à une rentabilité globale non mesurée.

Les espaces intermédiaires P1F sont une piste de déploiement et de recherche. Une filière, un groupement d’entreprises ou une coopération entre eau et énergie peut mutualiser certaines connaissances avant de construire un commun territorial. La définition des interfaces, des droits d’accès et des règles de validation devrait permettre de relier progressivement ces patrimoines. Le test favorable à P1F dans plusieurs configurations invite à étudier les architectures fédérées plutôt qu’à imposer une centralisation. La véritable question n’est pas la taille maximale du réseau, mais la combinaison de sa valeur cognitive, de ses coûts de transaction et de sa capacité à faciliter des interventions collectives. Ces perspectives ne constituent pas un résultat empirique supplémentaire.

## 13. Discussion : création de valeur, économies et limites de l’attribution

### 13.1. Un bilan économique explicite, sans addition des bancs

L’ensemble des expériences permet de séparer cinq contributions : amélioration des décisions sur des problèmes existants ; économies de résolution et de validation ; couverture de problèmes plus complexes ; déplacement de la frontière des possibles par acquisition ou recombinaison ; enfin productivité et résilience des apprentissages. Pour une architecture i, la valeur nette du périmètre est la valeur brute des interventions et revenus extérieurs mesurés, moins les investissements, le fonctionnement et tous les coûts supplémentaires d’apprentissage et d’IA. Les économies incluses dans un coût réduit ne sont pas ajoutées une seconde fois. Les effets non monétaires (continuité, qualité de service, résilience, préservation du vivant, équité) sont conservés comme critères ou contraintes distincts lorsque la conversion en valeur monétaire n’est pas justifiée.

Pour un véritable bilan territorial, avec un taux d’actualisation r et des flux annuels mesurés, l’avantage économique de MTI serait la somme actualisée des différences de valeur nette entre les trajectoires avec et sans MTI, en tenant compte des coûts de lancement, de maintenance et d’obsolescence et de la valeur résiduelle des actifs non déjà comptabilisée. Les simulateurs présents utilisent des unités synthétiques et des flux non actualisés. Aucune valeur résiduelle monétaire ne leur est ajoutée. Il est impossible de convertir directement les gains de ces bancs en PIB ou en euros sans données réelles sur les projets et sur le contrefactuel.

*Tableau 74 — Bilan comparatif des principaux périmètres économiques à vingt ans.*

| Banc / unité propre | Comparaison | Brut | Coûts | Net ou valeur¹ |
| --- | --- | --- | --- | --- |
| Décisions répétées, espace fixe | P1 / gain sur P0 | 432,1 | 84,2 | 347,9 |
| Décisions répétées, espace fixe | P3C / gain sur P0 | 941,1 | 167,3 | 773,8 |
| Décisions répétées, espace fixe | P5 / gain sur P0 | 1 000,1 | 280,9 | 719,2 |
| Scénario comptable, espace fixe | P5 / gain sur P0 | 1 000,1 | 220,7 | 779,4 |
| Graphe élargi, interventions | P0 | 1 248,6 | 206,0 | 1 042,6 |
| Graphe élargi, interventions | P1 | 1 554,8 | 221,8 | 1 333,0 |
| Graphe élargi, interventions | P3C | 2 966,0 | 234,6 | 2 731,4 |
| Graphe élargi, interventions | P4R | 3 781,6 | 377,1 | 3 404,4 |
| Graphe élargi, interventions | P5 | 3 758,9 | 380,5 | 3 378,5 |
| Trajectoires, très fortes interactions | P0 à horizon 20 | — | Partiels | 192,66¹ |
| Trajectoires, très fortes interactions | P4R | — | Partiels | 294,32¹ |
| Trajectoires, très fortes interactions | P5 prudent | — | Partiels | 295,00¹ |
| Frontière évolutive, couplage | P4R fixe | 112,62 | 30,32 | 82,31 |
| Frontière évolutive, couplage | P4R évolutif | 131,35 | 40,96 | 90,38 |
| Frontière évolutive, couplage | P5 candidat | 132,77 | 41,83 | 90,94 |
| Recombinaison, p = 0,97, rareté 25 % | P4R | 324,26 | 44,44 | 279,83 |
| Recombinaison, p = 0,97, rareté 25 % | P5 sans MIN | 325,03 | 43,09 | 281,94 |
| Recombinaison, p = 0,97, rareté 25 % | P5 MIN sélectif | 330,90 | 45,76 | 285,14 |
| S12 central, p = 1 | P1R | 3 700,55 | 586,42 | 3 114,12 |
| S12 central, p = 1 | P5 | 3 700,49 | 658,41 | 3 042,08 |
| S12 partage large, coûts × 0,25, p = 1 | P1R | 3 771,73 | 565,83 | 3 205,90 |
| S12 partage large, coûts × 0,25, p = 1 | P1F | 3 800,10 | 571,73 | 3 228,38 |
| S12 partage large, coûts × 0,25, p = 1 | P5 | 3 831,42 | 596,00 | 3 235,41 |

*¹ Valeur avec investissements déduits, mais sans coûts spécifiques d’architecture. Les lignes « gain sur P0 » omettent la valeur conventionnelle commune ; les autres représentent des niveaux du périmètre simulé. Les unités, modèles, demandes et coûts diffèrent entre blocs : ils ne peuvent être additionnés. Le banc de méta-apprentissage S9 fournit des indicateurs de qualité et de coût en observations ; le rejeu S10 les relie à une comptabilité économique hypothétique, présentée séparément aux tableaux 51–55. Aucun de ces blocs n’est une prévision macroéconomique. Le banc S11 évalue le routage cognitif et les coûts de sélection dans des mondes mixtes (tableaux 57–62), sur un nouveau périmètre non additionnable. La section 12 présente les réplications et le nouveau banc S12, qui n’est pas additionnable aux autres périmètres.*

Le premier rejeu suggère un gain net total de P5 de 8,49 % sur P0, ou 9,20 % dans le scénario de réutilisation conditionnelle. Dans ce dernier, le supplément net de P5 est 2,24 fois celui de P1 (+123,9 %) ; cette comparaison des suppléments ne signifie pas une multiplication de l’activité territoriale. Dans le graphe élargi, le supplément net sur P0 est 8,04 fois celui de P1, mais la base commune est différente et une partie des activités conventionnelles est omise. La différence entre ces ratios montre pourquoi la publication des valeurs absolues, des coûts et du dénominateur est indispensable. Dans ce même graphe, les niveaux nets de P5 (3 378,5) et P0 (1 042,6) donnent un écart de +224,0 %, et la comparaison avec P1 (1 333,0) donne +153,5 %. Le comparateur P4R (3 404,4) conduit à −0,8 %, non significatif. Le rejeu S10, dans un autre périmètre, obtient des gains nets importants lorsque les structures sont transférables et une perte lorsque ce n’est pas le cas. Ces deux résultats doivent être lus ensemble, sans addition ni extrapolation de pourcentages au PIB. Dans le modèle à espace fixe, P3C conserve un avantage net sur P5 (773,8 contre 719,2 unités de supplément net sur P0) : la valeur brute additionnelle de P5 ne couvre pas son coût marginal. Même dans le scénario comptable de réemploi, le classement entre ces deux architectures reste proche. Ce contre-exemple est central : une architecture plus riche n’est justifiée que par la valeur de ses fonctions supplémentaires.

![Figure 31](figures/figure-504-FR.png)

*Figure 31 — Deux bilans économiques avec coûts explicites. Panneau gauche : scénario comptable de réemploi, valeurs supplémentaires par rapport à P0. Panneau droit : graphe de capacités élargi, niveaux du périmètre des interventions. Les échelles ne sont pas comparables.*

### 13.2. Ce que montrent les expériences et ce qu’elles ne montrent pas

*Tableau 75 — Statut des hypothèses étudiées.*

| Hypothèse | Résultat conditionnel et limite |
| --- | --- |
| Apprentissage intensif et maîtrise | Des moteurs statistiques entraînés atteignent près de 99 % de solutions exactes dans des modèles sectoriels fidèles ; le biais de modèle réduit fortement la maîtrise. Aucun résultat de perfection universelle. |
| Transfert et économie de résolution | Le transfert de stratégies et de structures réduit le regret ou le budget d’observations dans les contextes apparentés ; les gains de temps et de coût réels restent à mesurer. |
| Interdépendances et gouvernance | L’avantage relatif du modèle global augmente dans les interactions denses ; la taille combinatoire seule ne suffit pas. Les méthodes humaines sont des proxies algorithmiques. |
| Capital cognitif et complexité | Les stocks et la couverture divergent dans le graphe élargi, grâce surtout au ciblage et au réinvestissement ; P4R est proche de P5. |
| Frontière des possibles | Dans le modèle couplé, l’acquisition de capacités déplace l’optimum moyen de 13,76 % ; technologies prédéfinies et coûts hypothétiques. |
| MIN et expertise complémentaire | Avantage selon la rareté et la pertinence des informations ; recours systématique souvent défavorable ; rentabilité réelle non estimée. |
| Méta-apprentissage sans MIN | Économie de 75 % aux checkpoints comparés et plus de problèmes franchissant Q ≥ 99 % à budget égal ; pas de garantie de transfert universel. |
| Méta-apprentissage continu | Récupération partielle des performances après une rupture ; pas de gain cumulatif démontré sur une structure stable déjà apprise. |
| Supériorité économique de P5 sur P4R | Non démontrée de façon générale. S10 montre un gain net important dans les régimes transférables et une perte sans structure commune forte ; le résultat dépend des hypothèses de coûts et de valeur. |
| Effet macroéconomique sur la Martinique | Non démontré ; les modèles ne sont pas calibrés et aucune validation sur données réelles n’a été effectuée. |
| Réinvestissement des économies d’apprentissage | S10a : +46,53 unités dans le régime stable, par rapport à P5-B sans réinvestissement ; gain conditionnel, pas de validation économique réelle. Les deux canaux ne sont pas additifs. |
| Sélection des fonctions cognitives | S11 : détection de structures apparentées dans des jeux mixtes à partir de descripteurs ; activation conditionnelle efficace, mais coûts de sélection et d’entraînement susceptibles d’annuler le gain. |
| Robustesse des mécanismes S9–S11b | Les reprises sur 80 nouveaux mondes par régime et les tests cognitifs ciblés à 800 confirment les principaux résultats conditionnels. Préentraînement et générateurs communs ; pas de validation externe. |
| Valeur propre de l’organisation (S12) | À moteur et règles d’investissement égaux, l’apprentissage local est retenu aux coûts centraux. Avec partage large et coûts réduits, gain limité dans les régimes très transférables ; P1F peut être compétitif. |

L’absence d’avantage substantiel sur P4R n’est pas nécessairement une réfutation de MTI : P4R représente déjà une forme organisée de MTI. Mais elle invalide l’idée qu’un module ajouté procure automatiquement de la valeur nette. Le résultat de non-régression théorique porte sur le maximum atteignable, pas sur la qualité de l’évaluation ou le coût de la décision. Le contrôle par repli statistique réduit les pertes, mais n’offre pas une certitude opérationnelle. Le MIN pourrait devenir un module auxiliaire et relativement léger, tandis que les compilateurs, l’IA et le LTAA produisent la majeure partie de l’intelligence territoriale ; c’est une hypothèse à vérifier, non une conclusion de rentabilité réelle. S10 précise cette distinction : le gain économique du méta-apprentissage peut être substantiel lorsque les ressources libérées trouvent des usages rentables, mais la calibration, le maintien d’un portefeuille et les audits peuvent aussi détruire de la valeur. Le gain de la méthode continue sur la méthode initiale doit être distingué de celui du transfert lui-même.

S11 apporte une condition supplémentaire : le transfert peut être détecté à partir de descripteurs de contexte, sans connaître le type latent, mais la meilleure politique de détection ne maximise pas nécessairement la valeur nette. Le coût du préentraînement et le prix des observations peuvent inverser les classements. Une architecture MTI frugale doit disposer d’une politique de désactivation et d’un budget d’acquisition d’information fondé sur la valeur attendue, tout en respectant des contraintes de sûreté et de qualité. Le calcul du maximum atteignable et la valeur réalisée par un portefeuille coûteux restent distincts. S12 impose des méthodes de recherche et règles de réinvestissement communes à P1R, P1F et aux variantes collectives. Sa conclusion principale est défavorable au partage aux coûts centraux ; à faibles coûts et forte transférabilité, les gains nets restent modestes. La valeur de l’organisation ne peut donc pas être postulée. Le choix d’une forme fédérée ou intégrée doit lui-même être soumis à un test de rendement.

*Tableau 76 — Quatre questions scientifiques et niveaux de preuve.*

| Question | Réponse à ce stade |
| --- | --- |
| Une architecture collective augmente-t-elle la valeur par rapport à un territoire sans MTI ? | Oui dans plusieurs bancs et, pour S10b, dans les régimes apparentés ou de rupture ; non dans le régime sans structure commune forte. P0/P1 sont des proxies algorithmiques, non des mesures humaines. S11 confirme des gains dans les mondes mixtes sous certaines hypothèses de coûts. |
| P5 apprend-il plus efficacement que P4R ? | Oui pour certains contextes transférables : réduction du budget d’observations et augmentation des résolutions de qualité élevée ; l’actualisation continue aide surtout après rupture. |
| Cet avantage cognitif devient-il un avantage économique cumulatif ? | S10 met en évidence une rentabilité conditionnelle du réinvestissement, sous hypothèses explicites ; aucun gain macroéconomique ni coût réel de MTI n’est démontré. S11 confirme la sensibilité aux coûts d’entraînement et au prix des observations ; aucune domination générale. |
| Une mutualisation territoriale intégrée surpasse-t-elle une organisation conventionnelle renforcée ou fédérée ? | Non dans le test principal S12. Oui, pour certains régimes et coûts réduits dans une sensibilité exploratoire, mais les écarts sont faibles ; le test isole la circulation des connaissances, pas tout MTI. |

### 13.3. Limites de validité et conditions de falsification

La validité interne est limitée par des espaces de choix finis, des structures statistiques favorables au transfert dans certains régimes, des proxies simplifiés du comportement humain et des budgets de recherche parfois différents. Les jeux dits fidèles sont correctement spécifiés par construction. Les algorithmes exacts peuvent exploiter des décompositions et rendre inutile l’apprentissage intensif. Les scénarios futurs sont connus dans certains bancs, contrairement aux conditions réelles. Des effets de saturation, d’horizon et de mauvaise spécification ont été observés. Les méthodes de méta-apprentissage utilisent des familles connues et ne réalisent ni autojeu neuronal de type AlphaZero ni génération libre de lois scientifiques. Les validations opérationnelles sont des critères de modèle ou de performance, non des certifications métier. Le rejeu S10 ne produit pas ses propres nouveaux jeux : la réutilisabilité des capacités candidates, la valorisation linéaire de Q, les prérequis, les retours récurrents et les coûts sont hypothétiques. La sélection des politiques repose sur des audits synthétiques dont l’optimum est accessible à l’évaluateur ; aucun accès à la vérité n’est accordé à la politique avant la décision opérationnelle. Les résultats sont conditionnels aux 72 mondes initiaux et ne constituent pas des milliers de mondes indépendants.

La validité externe est plus limitée encore. Les valeurs économiques, les coefficients de rareté, de transfert et de réussite, les coûts unitaires et les règles de réinvestissement sont des hypothèses exploratoires. Les technologies, les compétences, les institutions, les contraintes de financement et les demandeurs réels ne sont pas modélisés dans leur intégralité. Les résultats ne sont pas des taux de performance des équipes martiniquaises, ni des prévisions de prix, de PIB ou de budgets. La taille des échantillons, les graines et les intervalles sont documentés, mais ils ne couvrent pas les erreurs de structure. Une réplication indépendante, une comparaison avec les meilleurs solveurs classiques à information et ressources égales et une évaluation prospective sur des problèmes réels sont nécessaires. La réplication statistique de S9–S11b et le grand échantillon S12 diminuent l’incertitude de Monte-Carlo, pas le biais de spécification. Les contrôles ciblés à 800 ne sont pas des trajectoires complètes. P1R et P1F améliorent la pertinence du comparateur à méthodes égales, mais S12 est un modèle de tâches à six actions, sans véritable stratégie intersectorielle de développement. Les coûts organisationnels et la fréquence de structures communes ne sont pas calibrés.

L’hypothèse centrale serait affaiblie si, dans des problèmes réels suffisamment complexes et des contextes correctement calibrés, la référence professionnelle augmentée par IA atteint des performances comparables à MTI pour un coût inférieur ; si les capacités transférées nécessitent autant de validation que leur reconstruction ; si le coût du méta-apprentissage dépasse les ressources libérées ; ou si le réinvestissement n’ouvre pas de nouvelles possibilités de valeur publique. Ces critères doivent être définis avant l’évaluation, pour éviter de modifier les comparateurs après observation des résultats. L’hypothèse propre à l’organisation serait affaiblie si des réseaux conventionnels ou fédérés fournissaient une valeur cognitive comparable à coût inférieur, comme le suggèrent certaines configurations de S12. Les critères de qualité et de sûreté, les coûts incrémentaux du partage, la valeur des stratégies conjointes et les alternatives de gouvernance devront être fixés avant les pilotes réels.

### 13.4. Déploiement expérimental et comptabilité réelle

Conformément au Livre blanc [15, chap. 6, 9, 20–21, 23], commencer par un problème précis, un responsable identifié et les données existantes (existing-data-first), avant d’ajouter une instrumentation. Les trois domaines étudiés constituent des candidats et non une obligation de lancement simultané. Pour chacun, fixer les critères de service et de sécurité, les coûts complets, une référence professionnelle forte et une règle d’arrêt. Le mode miroir compare les propositions du LTAA aux décisions des équipes sans exécution ; toute autonomie ultérieure est bornée, progressive et révocable. Les modèles doivent être validés sur des périodes et sites indépendants.

Une comparaison exigeante doit également confronter des outils classiques, des IA individuelles, un apprentissage mutualisé et des architectures enrichies disposant de ressources comparables. Le LTAA pourrait apprendre quand privilégier un modèle physique, un modèle statistique, un expert ou une expérimentation. Il faut mesurer le temps informatique, le délai de validation, les coûts d’acquisition et de maintenance, les économies de réutilisation et les effets nets. Les bancs de cette étude testent plusieurs de ces mécanismes, sans prétendre représenter toutes les externalités ni tous les états endogènes du territoire. P1R et P1F doivent être conservés comme références organisationnelles exigeantes dans les futurs pilotes.

*Tableau 77 — Postes d’une future comptabilité économique complète.*

| Poste à chiffrer en conditions réelles | Base d’estimation proposée |
| --- | --- |
| Équipe et expertise | ETP × coût chargé ; missions MIN × coût moyen |
| Données et modèles | Licences, instrumentation, intégration et maintenance |
| Calcul et IA | Heures de calcul, usage des modèles, stockage |
| Validation et déploiement | Pilotes, audits, sécurité, formation et accompagnement |
| Économies et valeur | Études évitées, gains de service, pertes réduites, bénéfices non monétaires |

L’évaluation des coûts devra distinguer le socle commun et les coûts incrémentaux de chaque module : personnels, outils et calcul, données, construction et mise à jour des modèles, sécurité, validation, formation et accompagnement. Les économies en heures doivent être valorisées selon l’usage réellement évité ou la réaffectation des ressources. Un euro réinvesti n’est plus disponible comme économie budgétaire ; son rendement doit être mesuré séparément. La comptabilité doit empêcher le cumul artificiel de la valeur des connaissances, de celle des décisions qui en découlent et des revenus déjà produits.

Pour le MIN, un pilote de 100 micro-missions est proposé : vingt dans chacun des domaines eau, énergie, logistique, économie bleue et gouvernance. Dans chaque domaine, quatre missions relèvent des connaissances publiques, quatre de la modélisation, quatre de la validation et contextualisation, quatre de l’accès aux informations non publiques et quatre de l’accès à des acteurs ou équipements. Les modalités sont IA seule avec outils autorisés, expert seul, expert assisté par IA et IA recourant sélectivement au MIN. Le cahier des charges, les critères d’acceptation, les délais et les ressources sont définis avant test ; l’évaluation est indépendante et en aveugle lorsque possible. Les coûts, la qualité, la nouveauté, la fiabilité, la faisabilité, les erreurs, le délai et la réutilisabilité sont enregistrés. La stratification ne représente pas encore la fréquence naturelle des demandes. Le protocole est fourni en supplément ; aucune micro-mission réelle n’a été effectuée.

Les premiers pilotes sectoriels devront comparer le mode miroir de MTI à des pratiques professionnelles et des solveurs de référence. Les recommandations ne seront pas automatiquement exécutées. Les responsables humains déterminent les critères de service et d’équité, les contraintes environnementales et les décisions structurantes. Les données devront respecter les autorisations, les droits de propriété, la confidentialité, la cybersécurité et la concurrence. La mutualisation devra permettre le retrait d’une capacité invalide, le suivi des versions et la réversibilité. Le LTAA pourra alors sélectionner les apprentissages selon leur rendement attendu, en mesurant leur valeur résiduelle.

### 13.5. Programme de recherche : validation opérationnelle et boucle endogène

Le rejeu S10 établit un premier couplage conditionnel entre la productivité des apprentissages, leur réinvestissement et la valeur économique. L’étape suivante doit intégrer dans un même système la planification globale de trajectoires, la production de nouveaux jeux non prédéfinis et l’apprentissage de structures à partir des capacités effectivement acquises. Il faudra comparer sur des problèmes opérationnels martiniquais des équipes professionnelles augmentées ou non par IA, mesurer les coûts de calcul et de validation, évaluer la transférabilité sur des instances indépendantes et calibrer les fonctions de valeur. Les audits devront pouvoir apprécier une solution sans accès artificiel à un optimum exact. Une évaluation prospective préenregistrée, puis une étude de sensibilité factorielle, permettront de vérifier les seuils de rentabilité et les conditions d’un MTI frugal. Un axe complémentaire consiste à intégrer les compilateurs symboliques et les grands modèles de langage (LLM) de TLA : formalisation de fiches de connaissances, contextualisation et validation prospective à l’aveugle. Un protocole préenregistré, avec scellement cryptographique des critères et des résultats attendus avant évaluation, permettra de tester leur apport indépendamment des bancs statistiques. Aucun résultat de cet axe n’est revendiqué ici. Le banc S11 établit la faisabilité conditionnelle d’un premier routage statistique, mais ni l’amélioration continue du sélecteur sur des problèmes opérationnels ni la rentabilité de ses descripteurs ne sont démontrées. Les futurs pilotes devront mesurer la fréquence réelle des structures communes et les coûts d’identification, tester des contraintes de qualité et distinguer l’information publique, le contexte local et le savoir-faire externe. Les espaces intermédiaires (filières, groupements interprofessionnels, coopérations public-privé) doivent être évalués comme configurations de déploiement à part entière. On pourra comparer la mutualisation locale et fédérée à la mise en commun territoriale, puis mesurer la valeur propre des interventions conjointes, sans récompenser a priori le niveau d’intégration le plus élevé. Une comparaison future d’algorithmes d’apprentissage par renforcement profond avec les meilleurs solveurs exacts ou heuristiques, à information et coûts comparables, permettra d’éprouver plus directement l’inspiration Game Learning.

## 14. Conclusion

L’objectif du projet Martinique Territoire Intelligent n’est pas de remplacer les acteurs par une IA, ni de multiplier les analyses produites. Il est de mettre en place une architecture collective capable de transformer les problèmes en connaissances, les connaissances en capacités, les capacités en solutions reproductibles, et les solutions en valeur. L’apprentissage intensif dans un modèle du monde peut produire rapidement une capacité de résolution ; sa maîtrise n’a de valeur que dans son domaine de validité. La réutilisation, la combinaison et l’apprentissage de structures communes transforment cette capacité en capital cognitif territorial.

Les bancs d’essai font apparaître trois résultats structurants : l’intérêt de la maîtrise des jeux augmente lorsque les interdépendances deviennent déterminantes ; l’acquisition de capacités peut déplacer l’optimum territorial ; la capitalisation de structures apprises peut réduire considérablement le nombre d’observations nécessaires et améliorer la capacité de réapprentissage après une rupture. Ils montrent aussi que des modèles simples saturent, que l’expertise systématique peut être coûteuse et contre-productive, et qu’un comparateur déjà organisé autour de l’apprentissage stratégique peut égaler l’architecture enrichie. Ils ne démontrent ni la croissance économique réelle de la Martinique ni la supériorité systématique de P5 sur P4R. La comparaison stratégique sans/avec MTI (P0/P1 contre P5) doit rester distincte de l’attribution des effets entre architectures partielles (P3C, P4, P4R et P5). Une performance comparable de P4R et P5 peut orienter vers un dispositif plus frugal ; elle ne suffit ni à réfuter ni à valider la rentabilité de MTI face au scénario sans MTI. Le rejeu économique S10 montre en outre que les économies d’observations peuvent être réinvesties pour accroître le patrimoine de capacités candidates et la valeur nette dans des environnements transférables. Dans le régime stable, P5-B gagne 46,53 unités en réinvestissant par rapport à la même méthode sans réinvestissement ; dans le régime sans structure commune forte, P5 perd de la valeur face aux références. La rentabilité du transfert est donc conditionnelle et exige une sélection de méthodes et de dépenses. P5 sans MIN est légèrement plus rentable que P5 dans le proxy d’expertise de ce rejeu ; ce résultat ne vaut pas pour toutes les missions possibles du MIN. Le contrôle à espace fixe montre également que P3C peut être économiquement préférable à P5 (773,8 contre 719,2 unités de supplément net). Dans le graphe de 360 familles, l’écart −25,9 unités face à P4R n’est pas statistiquement établi. Le contrôle exact de la section 8.1 atteint 99,50 % de la valeur optimale avec les informations de P3C dans une structure simple. Ces contre-exemples interdisent d’attribuer une supériorité générale au Game Learning ; la fidélité des modèles et la structure des problèmes sont déterminantes.

Le banc S11 montre enfin qu’un territoire apprenant peut, dans un environnement synthétique mixte, identifier une part importante des contextes où les structures acquises sont réutilisables. La sélection réduit le risque de transfert inadapté, mais supporte des frais propres et peut être moins rentable que le transfert systématique. Dans le scénario central à 50 % de probabilité initiale apparentée, P5 sélectif obtient 148,31 unités nettes contre 95,01 pour P1 et 100,88 pour P4R ; P5 systématique atteint 163,38 avec une qualité moyenne et un stock plus faibles. L’imputation intégrale des coûts d’entraînement annule l’avantage sélectif sur P1. La préservation des méthodes antérieures, la pertinence du transfert, le coût de sa détection et les contraintes de qualité doivent donc être appréciés conjointement. L’objectif n’est pas d’imposer systématiquement l’architecture la plus riche, mais d’identifier la configuration collective qui produit le plus de valeur dans les conditions réelles du territoire.

Les réplications sur de nouveaux mondes renforcent les résultats conditionnels du méta-apprentissage, de la résilience et du rejeu économique. Le banc S12 apporte un contrôle plus exigeant : cent acteurs disposent des mêmes méthodes, du même ciblage et de la même règle de réinvestissement. Sur 4 000 mondes, les coûts centraux conduisent les politiques sélectionnées à privilégier le local et P5 perd environ 72 unités face à P1R. Sous les hypothèses exploratoires de coûts organisationnels divisés par quatre et de partage large, la valeur nette de P5 dépasse celle de P1R de 29,52 unités et celle de P1F de 7,04 dans le régime entièrement transférable. Ces gains modestes n’établissent pas une supériorité générale, et la fédération peut constituer une solution pertinente. Le test ne mesure pas toute l’intelligence collective par intégration, en particulier la création de stratégies et d’activités nouvelles nécessitant plusieurs acteurs. L’intérêt réel de MTI face à une organisation conventionnelle performante reste une hypothèse à éprouver, non une conclusion de rentabilité validée.

La contribution proposée est méthodologique : évaluer la production d’intelligence territoriale par sa qualité, son coût, sa transférabilité, sa capacité à ouvrir de nouvelles possibilités et son aptitude à se renouveler. La finalité demeure celle du Livre blanc : autonomie cognitive forte, autonomie décisionnelle bornée, au service de la qualité de vie, de la résilience, de la valeur publique et du vivant. Une étape décisive sera la validation sur des problèmes opérationnels martiniquais et l’intégration endogène des deux jeux dans une architecture qui actualise ses modèles à partir des capacités réellement acquises. Le premier couplage économique du méta-apprentissage et du réinvestissement est testé ici, mais sa calibration et la preuve de rentabilité réelle restent ouvertes. Il s’agit d’apprendre non seulement à jouer au mieux aux jeux existants, mais aussi à construire, maîtriser et réutiliser de nouveaux jeux qui rendent possibles de meilleures trajectoires de développement.

## Références bibliographiques

[1] Brown, T. B. et al. (2020). Language Models are Few-Shot Learners. NeurIPS 33. https://arxiv.org/abs/2005.14165

[2] Silver, D. et al. (2018). A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play. Science, 362, 1140–1144. https://doi.org/10.1126/science.aar6404

[3] Schrittwieser, J. et al. (2020). Mastering Atari, Go, chess and shogi by planning with a learned model. Nature, 588, 604–609. https://doi.org/10.1038/s41586-020-03051-4

[4] Hafner, D. et al. (2025). Mastering diverse control tasks through world models. Nature, 640, 647–653. https://doi.org/10.1038/s41586-025-08744-2

[5] Pan, S. J. & Yang, Q. (2010). A Survey on Transfer Learning. IEEE TKDE, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191

[6] Zheng, S. et al. (2022). The AI Economist: Taxation policy design via two-level deep multiagent reinforcement learning. Science Advances, 8(18). https://pubmed.ncbi.nlm.nih.gov/35507657/

[7] Janner, M., Fu, J., Zhang, M. & Levine, S. (2019). When to Trust Your Model: Model-Based Policy Optimization. NeurIPS 32. https://arxiv.org/abs/1906.08253

[8] DEAL Martinique (2023). Eau potable. https://www.martinique.developpement-durable.gouv.fr/eau-potable-a43.html

[9] Observatoire SISPEA (2024). Agence Martinique, données 2024. https://services.eaufrance.fr/agence/08/2024

[10] US EPA. EPANET — Application for Modeling Drinking Water Distribution Systems. https://www.epa.gov/water-research/epanet

[11] EDF Martinique (2024). Bilan 2023 et perspectives 2024, 27 mars. https://www.edf.mq/edf-en-martinique/l-actualite-en-martinique/toutes-les-actualites/bilan-2023-et-perspectives-2024

[12] Vázquez-Canteli, J. R., Dey, S., Henze, G. & Nagy, Z. (2020). CityLearn: Standardizing Research in Multi-Agent Reinforcement Learning for Demand Response and Urban Energy Management. Prépublication. https://arxiv.org/abs/2012.10504

[13] Bilionière, M. & Salibekyan-Rosain, Z. (2023). En Martinique, les produits alimentaires sont 40 % plus chers qu’en France métropolitaine. Insee Analyses Martinique, 63, 11 juillet 2023 (données 2022). https://www.insee.fr/fr/statistiques/7649202

[14] Préfecture de la Martinique (2024). Protocole d’objectifs et de moyens de lutte contre la vie chère (signé le 16 octobre 2024). https://www.martinique.gouv.fr/Actualites/Protocole-d-objectifs-et-de-moyens-de-lutte-contre-la-vie-chere

[15] Tanic, É. (2026). Martinique Territoire Intelligent — Livre blanc : transformer les contraintes insulaires en capacités grâce à l’intelligence artificielle et à l’intelligence collective. Également diffusé sous le titre Et si l’IA pouvait rendre un territoire plus intelligent ? La Martinique comme territoire apprenant à l’âge de l’intelligence artificielle. Version de référence V7b, 97 p. de texte paginé, fournie par l’auteur.

[16] Tanic, É. (2026). TLA — Territorial Learning Architecture: an open research architecture for AI-assisted territorial learning. Dépôt de recherche : https://github.com/emiletanic/territorial-learning-architecture. DOI indiqué dans le README du dépôt : https://doi.org/10.5281/zenodo.22923636 (notice Zenodo non consultable lors du contrôle).

[17] Romer, P. M. (1990). Endogenous Technological Change. Journal of Political Economy, 98(5, Part 2), S71–S102. https://doi.org/10.1086/261725

[18] Cohen, W. M. & Levinthal, D. A. (1990). Absorptive Capacity: A New Perspective on Learning and Innovation. Administrative Science Quarterly, 35(1), 128–152. https://doi.org/10.2307/2393553

[19] Teece, D. J., Pisano, G. & Shuen, A. (1997). Dynamic capabilities and strategic management. Strategic Management Journal, 18(7), 509–533. https://doi.org/10/d9mr5f

[20] Weitzman, M. L. (1998). Recombinant Growth. Quarterly Journal of Economics, 113(2), 331–360. https://doi.org/10.1162/003355398555595

[21] Vaccaro, M., Almaatouq, A. & Malone, T. W. (2024). When combinations of humans and AI are useful: A systematic review and meta-analysis. Nature Human Behaviour, 8, 2293–2303. https://doi.org/10.1038/s41562-024-02024-1

[22] Si, C., Yang, D. & Hashimoto, T. (2025). Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers. ICLR. https://arxiv.org/abs/2409.04109

[23] Brodeur, A. et al. (2026). AI-assisted teams outperform AI-led teams but not human-only teams in assessing research reproducibility in quantitative social science. Proceedings of the National Academy of Sciences, 123(22), e2524747123. https://doi.org/10.1073/pnas.2524747123 Correction éditoriale signalée : https://pubmed.ncbi.nlm.nih.gov/42406974/.

[24] Hospedales, T., Antoniou, A., Micaelli, P. & Storkey, A. (2022). Meta-Learning in Neural Networks: A Survey. IEEE Transactions on Pattern Analysis and Machine Intelligence, 44(9), 5149–5169. https://doi.org/10.1109/TPAMI.2021.3079209

### Disponibilité des données, reproductibilité et transparence

Les programmes, graines, paramètres, résultats bruts et notices des douze bancs sont fournis dans le dossier autonome TAL_MTI_materiel_supplementaire_V014.zip, daté du 30 novembre 2026. La table finale identifie les archives par banc. Les codes techniques d’archives servent à la reproduction et ne sont pas des renvois à d’autres manuscrits. S9–S11 répliqués et S12 sont réunis dans le sous-dossier S12_repliques/TAL_V014_reproductibilite.zip : scripts Python, fichiers appariés, résultats détaillés, graines, contrôles et empreintes SHA-256. Le manuel utilisateur et les instructions de reproduction complémentaires sont joints. Les contrôles vérifient les identités comptables, les tailles des échantillons, les résultats finis et l’absence de doublons. Les échantillons, les dépendances et les limites sont documentés. Les résultats sont reproductibles conditionnellement aux paramètres et ne constituent pas une validation externe. Le dépôt de recherche de référence est https://github.com/emiletanic/territorial-learning-architecture ; les fichiers du présent manuscrit n’y sont pas encore déposés. L’archivage public daté (Zenodo ou dépôt équivalent), la vérification des liens et la validation finale par l’auteur restent des étapes préalables à la soumission.

*Tableau 78 — Correspondance entre les sections et les archives techniques du supplément autonome.*

| Sections | Expérience / fichier |
| --- | --- |
| 4 | Premiers contrôles, mutualisation, transfert, entraînement intensif — scripts et CSV S1 ; archives techniques 02 à 04. |
| 5–6 | Moteurs sectoriels, rejeu et scénario comptable — S2 (04b et TAL_economies_apprentissage.csv). |
| 7 et 10.1–10.2 | Graphes restreint/élargi, test de méthodes extérieures — S3 (05). |
| 8 | Interactions simples et denses, réplication, réutilisation — S4 (06). |
| 9.1–9.3 | Planification à horizon égal, bibliothèque de politiques, méta-choix — S5 (07). |
| 9.4 | Couplage trajectoires et capacités — S6 (08). |
| 10.3–10.5, 13.4 | Recombinaison, sélection du MIN et protocole des micro-missions — S7 (09). |
| 11.1–11.2 | Transfert de structures statistiques — S8 (010). |
| 11.3–11.5 | Méta-apprentissage continu — S9 (011). |
| 11.6–11.9 | Rejeux dynamiques, comparaison élargie et réinvestissement — S10 (TAL_V012_reproductibilite.zip). |
| 11.10 | Mondes mixtes et activation sélective, conditionnement des informations directes, coûts et ablations — S11 (TAL_S11_reproductibilite.zip). |
| 12.1–12.4 | Réplications de S9, S10a/S10b et S11b — S12_repliques/TAL_V014_reproductibilite.zip ; scripts replicate_s9.py, s9_targeted.py, replay_s9_s10.py, s11_replay.py et s11_targeted.py. |
| 12.5–12.10 | S12 : organisation, comparateur P1R et fédération P1F — même archive ; s12_original.py, s12_sensitivity.py et fichiers s12_*.csv. |
| Annexe de reproduction | Manuel utilisateur des simulations TAL (bancs S1–S11) et complément S12/réplications (README, guide de démarrage et instructions dans l’archive). |

Déclaration relative à l’utilisation de l’intelligence artificielle : la conception de cette recherche, la formalisation des hypothèses, le développement des protocoles expérimentaux, la programmation des simulations, l’analyse des résultats, la recherche bibliographique et la rédaction du manuscrit ont bénéficié de l’assistance de ChatGPT, dans un processus itératif associant l’auteur et l’intelligence artificielle. DeepSeek, Gemini et Perplexity ont également été sollicités pour des relectures critiques ; leurs observations ont conduit notamment au renforcement des comparateurs, à la présentation des contre-exemples, à la qualification du Game Learning, à l’explicitation des dénominateurs et à l’augmentation des échantillons. Ces relectures ne constituent pas une expertise scientifique indépendante ni une évaluation par les pairs. L’auteur a défini les orientations scientifiques et conserve la responsabilité intellectuelle et éditoriale du manuscrit. L’IA n’est pas considérée comme coauteur. Les programmes, données synthétiques, résultats et documents méthodologiques sont mis à disposition dans le matériel scientifique complémentaire pour examen critique et reproduction. Le protocole de terrain n’a pas été exécuté.
