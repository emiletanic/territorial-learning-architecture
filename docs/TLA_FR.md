# TLA — Architecture d'apprentissage territorial

[PDF français](TLA_Territorial_Learning_Architecture_FR_final.pdf) · [English full text](TLA.md) · [English PDF](TLA_Territorial_Learning_Architecture_EN_v2a.pdf)

## Une architecture d'apprentissage assisté par l'IA pour les territoires

### Routage adaptatif des preuves (AER) et réutilisation contextualisée des expériences (CAER)

**Émile TANIC**

Version française — traduction de l'article anglais de septembre 2026  
Architecture de recherche ouverte / article de position destiné à GitHub

*Traduction assistée par IA, publiée le 30 novembre 2026 ; la version anglaise de référence reste accessible [ici](TLA.md). L’édition française au format PDF a été relue et validée par l’auteur le 1er décembre 2026.*

## Résumé

Les systèmes contemporains d'intelligence artificielle peuvent rechercher, synthétiser, raisonner et générer des solutions avec une rapidité croissante. En matière de gouvernance territoriale, cette capacité ne garantit toutefois pas que les bonnes preuves seront mobilisées, que l'incertitude réellement déterminante sera identifiée, ni que les expériences passées seront réutilisées plutôt que continuellement réanalysées.

Cet article présente **TLA (Territorial Learning Architecture)**, une architecture sociotechnique issue de travaux sur la mise en œuvre d'un territoire apprenant capable d'apprendre à apprendre. TLA s'organise autour de deux patrons de conception. Le **routage adaptatif des preuves (Adaptive Evidence Routing, AER)** adapte la profondeur de la recherche, du calcul et de l'intervention humaine à la quantité et à la nature des preuves effectivement nécessaires à une décision. La **réutilisation contextualisée des expériences (Context-Aware Experience Reuse, CAER)** ne réutilise une expérience passée qu'après avoir examiné les différences de contexte susceptibles d'en modifier le résultat.

AER et CAER reposent sur trois mémoires complémentaires : une **mémoire des preuves**, une **mémoire des connaissances compilées** et une **mémoire expérientielle**. La première préserve la possibilité de revenir aux sources originales, notamment par le RAG ; la deuxième évite de reconstruire sans cesse des synthèses déjà suffisamment stabilisées ; la troisième conserve ce qui a effectivement été essayé, avec son contexte, ses résultats, ses limites et ses conditions de transfert.

TLA ne prétend pas fournir un algorithme optimal, garantir la transportabilité causale ni avoir déjà démontré un gain de performance. Elle propose une architecture de recherche ouverte suffisamment précise pour être discutée et implémentée de différentes manières. La Martinique constitue le contexte initial de conception de ce cadre.

**Mots-clés :** intelligence artificielle ; planification urbaine ; aménagement du territoire ; gouvernance territoriale ; apprentissage organisationnel ; incertitude ; RAG ; connaissances compilées ; mémoire expérientielle ; réutilisation contextualisée ; expertise humaine ; expérimentation.

**Keywords:** artificial intelligence; urban planning; spatial planning; territorial governance; organizational learning; uncertainty; RAG; compiled knowledge; experiential memory; contextual reuse; human expertise; experimentation.

## 1. Introduction et origine de la démarche

Dans le cadre de sa proposition de mise en œuvre d'un **territoire apprenant capable d'apprendre à apprendre en Martinique — _Martinique Territoire Intelligent_ (Tanic, 2026)** — Émile Tanic a développé plusieurs concepts destinés à organiser l'utilisation de l'intelligence artificielle non seulement comme outil de génération de réponses, mais comme composante d'un système d'apprentissage territorial cumulatif.

Le point de départ est simple. Une autorité publique peut remplacer un modèle d'IA par un autre sans avoir appris pourquoi une intervention a réussi, pourquoi une autre a échoué, quelles informations lui manquent de manière récurrente ou quelles compétences doivent être mobilisées. L'apprentissage pertinent pour la gouvernance ne réside donc pas uniquement dans les paramètres des modèles. Il est distribué entre les modèles, les humains, les institutions, les preuves, les expériences et la mémoire organisationnelle.

TLA cherche à organiser cet ensemble. Sa question centrale est : **comment un système humain-IA peut-il déterminer ce qu'il lui reste à apprendre avant d'agir, puis conserver ce qu'il a appris afin de ne pas répéter inutilement le même travail cognitif ?**

Cette proposition s'inscrit dans un contexte où les administrations adoptent rapidement l'IA tout en rencontrant encore des difficultés à évaluer leurs investissements numériques et à transformer leurs expérimentations pilotes en capacités durables. L'OCDE relevait en 2026 que l'adoption de l'IA dans le secteur public était large, tandis que l'évaluation systématique des résultats demeurait insuffisante (OECD, 2026).

## 2. Ce que TLA affirme — et ce qu'elle n'affirme pas

TLA propose deux règles de conception : **adapter l'effort d'acquisition des preuves à la décision (AER)** et **réutiliser l'expérience en tenant compte du contexte (CAER)**. Elle propose également une organisation des mémoires permettant le fonctionnement de ces deux mécanismes.

TLA ne prétend **pas**, à ce stade, qu'AER constitue un algorithme optimal de métaraisonnement, que CAER peut établir automatiquement la transportabilité causale, ni qu'un wiki compilé est toujours plus efficace que le RAG. Ces questions relèvent des futures implémentations et évaluations.

Les briques mobilisées par TLA ont des antécédents établis : raisonnement à partir de cas, valeur de l'information, métaraisonnement, RAG, graphes et wikis compilés, provenance et transportabilité causale. La proposition de TLA concerne leur orchestration dans un système d'apprentissage territorial, par l'intermédiaire de deux patrons de conception suffisamment simples pour être compris, critiqués et testés indépendamment.

TLA s'inscrit également dans la tradition établie de l'**intelligence territoriale**. Des travaux récents de synthèse théorique décrivent celle-ci comme un processus participatif et collaboratif associant information, connaissances, technologie et coordination des acteurs pour soutenir le développement territorial, et la relient explicitement à l'apprentissage collectif et à la construction de capacités territoriales (Ouassou & Bakour, 2024). TLA ne revendique donc pas la nouveauté des idées d'apprentissage territorial, de participation des acteurs, de partage des connaissances ou de construction collective de capacités en elles-mêmes ; sa contribution proposée réside dans les mécanismes d'orchestration orientés IA présentés ici — notamment AER, CAER et la séparation explicite des preuves, des connaissances compilées et de la mémoire expérientielle.

> **Principe de cadrage :** proposer des mécanismes clairs et réfutables sans présenter leurs performances comme déjà démontrées.

## 3. Architecture générale

TLA place AER à l'entrée du processus décisionnel. AER détermine si le système peut s'arrêter aux connaissances déjà disponibles ou doit rechercher des preuves supplémentaires. Lorsqu'une expérience passée est disponible, CAER examine si son contexte autorise une réutilisation directe, une adaptation ou exige une nouvelle expérimentation locale.

Les ressources mobilisables sont volontairement hétérogènes : mémoire expérientielle, connaissances compilées, documents bruts via le RAG, raisonnement supplémentaire, expertise humaine et micro-expérimentation. L'intérêt de l'architecture réside précisément dans le fait que ces ressources **ne sont pas mobilisées systématiquement**.

~~~mermaid
flowchart LR
    P["Problème territorial / décision"] --> AER["AER : quelles preuves manquent encore ?"]
    AER --> E["Mémoire des preuves"]
    AER --> K["Connaissances compilées"]
    AER --> H["Expertise humaine"]
    AER --> R["Raisonnement assisté par des outils"]
    AER --> X{"Expérience comparable ?"}
    X -->|Oui| CAER
    CAER --> U["Réutiliser"]
    CAER --> A["Adapter"]
    CAER --> RE["Réexpérimenter"]
    AER --> M["Micro-expérimentation"]
    E --> D["Décision / action publique"]
    K --> D
    H --> D
    R --> D
    U --> D
    A --> D
    RE --> M
    M --> D
    D -->|Résultat observé| EM["Mémoire expérientielle"]
~~~

**Figure 1. Architecture simplifiée de TLA : AER sélectionne le niveau et la voie d'acquisition des preuves ; CAER gouverne la réutilisation des expériences antérieures.**

## 4. AER — Routage adaptatif des preuves

AER répond à une question opérationnelle : **que faut-il encore apprendre avant de pouvoir prendre une décision, et quel est le moyen fiable le moins coûteux d'acquérir cette information ?**

Le terme *routage* est important. AER ne suppose pas qu'une méthode fournit les meilleures preuves dans toutes les situations. Il oriente le problème vers la ressource la plus proportionnée à l'incertitude, au risque, à la réversibilité, au coût et aux connaissances déjà disponibles.

### 4.1 Une implémentation de référence volontairement naïve

Afin de rendre AER implémentable sans lui attribuer prématurément une sophistication mathématique, une première version peut être représentée par un arbre de décision heuristique :

1. Si les connaissances disponibles sont suffisantes au regard du risque et de la réversibilité : décider, agir et enregistrer la justification.
2. Si une expérience comparable existe : appliquer CAER avant de la réutiliser.
3. Si des connaissances compilées récentes et traçables suffisent : les utiliser.
4. Si une information factuelle précise ou récente manque : interroger la mémoire documentaire au moyen du RAG ou d'un mécanisme de recherche équivalent.
5. Si le problème exige encore de comparer des hypothèses : mobiliser des raisonnements ou des outils plus coûteux.
6. Si l'incertitude dépend d'une compétence spécialisée ou d'un jugement institutionnel : solliciter l'acteur humain approprié.
7. Si l'information n'existe pas encore et conditionne matériellement la décision : concevoir une micro-expérimentation délimitée.
8. À chaque étape : s'arrêter lorsque des informations supplémentaires ne sont plus susceptibles de modifier suffisamment la décision pour justifier leur coût ou leur délai.

Cette politique est volontairement simple. Elle constitue un point de départ pour l'implémentation et permet de comparer ultérieurement d'autres politiques de routage, notamment celles fondées sur la valeur de l'information ou le métaraisonnement.

TLA ne prescrit pas de méthode universelle de mesure de l'incertitude ou de détermination du niveau de preuve suffisant. Selon le domaine, cette appréciation peut associer la qualité et la concordance des sources, la calibration des modèles lorsqu'elle est disponible, les règles propres au domaine et la validation humaine. La définition de ces mécanismes constitue une question de recherche ouverte.

### 4.2 Pourquoi le routage peut faire gagner du temps

AER vise quatre formes de gaspillage : suranalyser une décision simple ; recalculer des connaissances déjà consolidées ; mobiliser un expert alors que les preuves existantes suffisent ; ou lancer une expérience alors qu'un cas suffisamment comparable existe déjà.

Le routage adaptatif n'est utile que si son coût propre reste inférieur aux ressources qu'il permet d'économiser. Les situations triviales ou déjà bien documentées doivent donc pouvoir contourner une partie du mécanisme.

Des travaux récents montrent que la valeur de l'information peut servir à arbitrer entre agir avec des informations incomplètes et demander des informations supplémentaires (Dong et al., 2026). TLA étend cette intuition à plusieurs sources de preuves sans imposer, à ce stade, une méthode d'estimation unique.

## 5. CAER — Réutilisation contextualisée des expériences

CAER part d'un constat : une expérience n'est pas réutilisable simplement parce qu'elle concerne le même sujet. Une intervention peut produire des résultats différents selon la population, les infrastructures, la réglementation, les compétences, les incitations et d'autres facteurs contextuels.

CAER propose donc trois issues : **réutiliser, adapter ou réexpérimenter**.

### 5.1 Une méthode minimale en quatre étapes

1. Extraire du cas source et de l'expertise disponible les variables contextuelles susceptibles d'influer sur le résultat.
2. Comparer le contexte source et le contexte cible et identifier les différences significatives.
3. Classer ces différences selon la plausibilité de leur influence sur le résultat. L'IA peut assister cette étape, mais le classement reste une hypothèse lorsqu'aucun mécanisme causal n'a été établi.
4. Choisir entre **réutiliser**, **adapter** et **réexpérimenter**. Si une seule différence paraît critique, préférer une micro-expérimentation ciblée sur cette différence plutôt que de répéter intégralement l'expérience source.

Lorsque des graphes causaux et les hypothèses nécessaires sont disponibles, la transportabilité causale offre un cadre plus rigoureux (Bareinboim & Pearl, 2013). En pratique territoriale, CAER devra généralement rester plus prudent : il produit une comparaison contextuelle argumentée, non une preuve automatique de transportabilité causale.

### 5.2 Exemple Martinique — Maroc — Japon

Supposons que l'intervention X ait produit un résultat positif en Martinique, mais aucun effet au Maroc. Un système japonais ne devrait ni faire la moyenne des deux résultats ni sélectionner le cas lexicalement le plus proche. CAER demande d'abord quelles différences entre les deux contextes pourraient raisonnablement expliquer la divergence, puis examine lesquelles existent au Japon. Si une seule variable contextuelle demeure déterminante, TLA peut proposer de tester uniquement cette variable localement.

## 6. Les trois mémoires

AER et CAER exigent que le système distingue différentes formes de connaissances. TLA propose trois mémoires fonctionnelles qui peuvent être implémentées à l'aide de technologies différentes.

| Mémoire | Contenu principal | Implémentation possible | Règle de gouvernance |
|---|---|---|---|
| **Mémoire des preuves** | Documents, données, textes juridiques, mesures | RAG / recherche / dépôt documentaire | Revenir à la source lorsque la précision, l'actualité ou la contestation l'exigent |
| **Mémoire des connaissances compilées** | Synthèses, concepts, relations, contradictions | Wiki, GraphRAG, graphe ou autre structure | Doit rester versionnée, datée et reliée aux preuves |
| **Mémoire expérientielle** | Interventions réelles et résultats observés | Fiches d'expérience structurées | Doit conserver le contexte, les limites, les échecs et les conditions de transfert |

~~~mermaid
flowchart LR
    E["Mémoire des preuves : que disent les sources ?"] -->|compiler / synthétiser| K["Connaissances compilées : que savons-nous actuellement ?"]
    K -->|retour aux preuves| E
    K -->|une incertitude non résolue peut déclencher une expérience| X["Mémoire expérientielle : qu'avons-nous réellement essayé ?"]
    X -->|confirmer / nuancer / invalider| K
    X -->|données, protocoles et résultats restent des preuves| E
    D["Décision / action"] -->|résultats observés| X
~~~

**Figure 2. Interdépendance des trois mémoires.**

### 6.1 Les flux entre les trois mémoires

Les trois mémoires ne sont pas des silos. Elles sont reliées par des transitions explicites qui doivent préserver la traçabilité et empêcher une synthèse générée par l'IA de devenir sa propre preuve.

| Origine | Destination | Transition / règle |
|---|---|---|
| Mémoire des preuves | Connaissances compilées | Synthèse à partir de preuves identifiables et récupérables |
| Connaissances compilées | Mémoire des preuves | Retour à la source pour vérification, actualisation ou contestation |
| Mémoire expérientielle | Connaissances compilées | Une expérience réelle peut confirmer, nuancer ou invalider une connaissance |
| Connaissances compilées | Mémoire expérientielle | Une incertitude non résolue peut conduire à une expérience lorsque l'information n'existe pas |
| Mémoire expérientielle | Mémoire des preuves | Données, protocoles et résultats expérimentaux demeurent disponibles comme preuves |
| Décision / action | Mémoire expérientielle | Les résultats observés après l'action enrichissent la mémoire expérientielle |

### 6.2 Fiche d'expérience minimale

Pour qu'une expérience soit réutilisable, elle doit être décrite de manière suffisamment compacte pour être retrouvée et comparée, tout en conservant les informations requises pour apprécier ses limites. TLA ne définit pas encore de norme technique ; elle propose le noyau sémantique minimal suivant.

**Problème → Contexte → Incertitude avant → Hypothèse → Intervention → Observation → Incertitude après**

| Champ | Contenu attendu |
|---|---|
| **Problème** | Question ou décision que l'expérience est destinée à éclairer |
| **Contexte** | Conditions territoriales, institutionnelles, techniques, sociales ou environnementales pertinentes |
| **Incertitude initiale** | Ce qui était inconnu ou insuffisamment établi avant l'expérience |
| **Hypothèse** | Proposition que l'expérience cherche à tester ou à départager |
| **Intervention** | Ce qui a effectivement été réalisé, y compris périmètre, durée et acteurs impliqués |
| **Observations / résultats** | Ce qui a effectivement été observé, en distinguant observation et interprétation |
| **Limites** | Ce que l'expérience ne permet pas de conclure et ses principales faiblesses |
| **Conditions de transfert** | Conditions dans lesquelles le résultat pourrait être réutilisé ailleurs |
| **Provenance et accès** | Sources, acteurs, données, date, version, droits d'accès et confidentialité |
| **Incertitude résiduelle** | Ce qu'il reste à apprendre après l'expérience |

### 6.3 Des états de connaissance plutôt qu'une promotion automatique

TLA ne propose pas une règle simpliste selon laquelle deux sources transformeraient automatiquement une affirmation en vérité. Les connaissances compilées peuvent recevoir des états explicites tels que **proposé, corroboré, contesté, validé expérimentalement, obsolète ou invalidé**.

Un changement d'état doit être traçable. Pour les affirmations importantes ou à fort impact, une validation humaine peut être requise avant de les présenter comme des connaissances consolidées. L'IA peut préparer la synthèse ; elle ne doit pas pouvoir créer une boucle fermée dans laquelle ses propres formulations deviennent leurs propres preuves.

### 6.4 RAG et Wiki : une complémentarité proposée, non un résultat universel

TLA propose d'utiliser les connaissances compilées pour éviter de reconstruire une compréhension déjà stabilisée et de revenir aux preuves lorsque la précision ou l'actualité l'exige. Cette complémentarité constitue une hypothèse architecturale, non une supériorité générale démontrée.

Une prépublication préenregistrée publiée en 2026 suggère précisément qu'aucune architecture n'est supérieure sur tous les critères : les approches de type wiki compilé peuvent faciliter certaines tâches de synthèse multidocumentaire, tandis que le RAG peut être plus efficace pour la recherche factuelle et consommer moins de jetons dans certaines configurations (Cochran, 2026, prépublication). Les travaux LLM-Wiki explorent quant à eux des structures de connaissances persistantes dans lesquelles les agents peuvent naviguer (Ming et al., 2026, prépublication).

## 7. Gouvernance, autorité humaine et contrôle des dérives

Une architecture destinée à la gouvernance territoriale ne peut traiter la légitimité comme un simple paramètre d'optimisation. Les décisions publiques doivent respecter les compétences légales, la protection des données, la transparence, la contestabilité et la responsabilité institutionnelle.

L'intervention humaine doit être adaptative, plutôt que permanente ou absente. Plus une décision est risquée, irréversible, normative ou contestable, plus l'autorité humaine compétente doit intervenir. L'humain n'est donc pas la réponse à toute incertitude ; les humains portent l'autorité, le jugement ou l'expertise là où ils sont nécessaires.

### 7.1 Règles de prévention des dérives pour les connaissances compilées

- Aucune connaissance compilée importante sans lien récupérable vers une preuve externe.
- Les contradictions sont conservées et signalées plutôt que supprimées pour fabriquer un consensus.
- Les synthèses sont datées et versionnées ; les connaissances peuvent devenir obsolètes.
- Les changements d'état — proposé, corroboré, contesté, validé, invalidé — sont traçables.
- Pour les décisions à fort impact, le dossier décisionnel doit permettre de reconstituer les sources, les hypothèses, les expériences passées, les outils d'IA et les validations humaines.

Ces règles visent la traçabilité du processus décisionnel. Elles ne prétendent pas rendre transparents les mécanismes internes de chaque modèle.

### 7.2 Micro-expérimentation et légitimité

Une micro-expérimentation ne doit jamais signifier qu'un territoire est libre d'expérimenter sur ses citoyens sans contrainte. Lorsqu'une action affecte les droits, la sécurité ou l'accès aux services, les contraintes légales et démocratiques priment sur la valeur informationnelle. Les travaux récents sur les bacs à sable réglementaires d'IA dans le secteur public soulignent précisément cette relation entre expérimentation, droit public, transparence et responsabilité (Okonjo, 2026).

## 8. Démarrage à froid

Une partie de la valeur de TLA provient d'une mémoire qui n'existe pas le premier jour. Le démarrage à froid doit donc être considéré comme une phase normale, non comme une exception.

**Phase 1 — Priorité aux preuves :** constituer une base documentaire solide et une recherche fiable avant de tenter de mettre en place une couche complète de connaissances compilées.

**Phase 2 — Documentation rétrospective :** documenter rétrospectivement un petit nombre d'expériences passées dont les résultats sont suffisamment connus.

**Phase 3 — Enregistrement prospectif :** enregistrer les nouvelles décisions et expériences au format TLA afin que la mémoire croisse naturellement.

Cette stratégie permet au système de procurer une valeur initiale par la recherche et la traçabilité, puis d'acquérir progressivement les bénéfices cumulatifs des connaissances compilées et de la mémoire expérientielle.

## 9. Limites et questions ouvertes

TLA est volontairement présentée comme une architecture ouverte. Plusieurs difficultés restent non résolues et deviennent ainsi des questions de recherche et d'ingénierie.

- **Mesure de l'incertitude.** TLA ne fournit pas encore de méthode universelle pour déterminer que le niveau de preuve disponible est suffisant.
- **Coût du routage.** AER n'est utile que si le coût de sélection d'une voie demeure inférieur au coût évité.
- **Transférabilité.** CAER réduit le risque de transfert naïf mais ne démontre pas automatiquement la transportabilité causale.
- **Erreur cumulative.** Les erreurs dans les preuves, les synthèses ou les expériences peuvent contaminer la mémoire si les mécanismes de révision sont insuffisants.
- **Démarrage à froid.** Les bénéfices du réemploi sont nécessairement moindres tant que les mémoires restent peu développées.
- **Coût organisationnel.** Documenter, versionner, vérifier et gouverner les connaissances nécessite du temps humain et des ressources.

Ces limites ne sont pas des problèmes à dissimuler ; elles comptent parmi les principales questions ouvertes auxquelles les futurs travaux sur TLA devront répondre.

## 10. Exemple illustratif : l'économie bleue en Martinique

Considérons la question : **comment la Martinique peut-elle accroître la valeur locale générée par les activités maritimes sans s'engager trop tôt dans des investissements lourds ?**

Un système d'IA générative peut fournir un espace d'idées : pêche, aquaculture, tourisme nautique, biotechnologies, énergie, logistique ou formation. TLA ne remplace pas cette exploration ; elle organise ce qui se passe ensuite.

AER vérifie d'abord si des expériences antérieures suffisamment proches sont disponibles. Si tel est le cas, CAER détermine si elles peuvent être réutilisées, adaptées ou doivent être testées à nouveau.

Les connaissances compilées fournissent ensuite une cartographie du secteur : acteurs, infrastructures, contraintes, réglementation, hypothèses déjà envisagées et contradictions connues.

Le RAG revient aux rapports ou aux données brutes pour vérifier une valeur récente, un texte juridique ou une affirmation contestée.

Une micro-mission humaine n'est sollicitée que lorsqu'une compétence spécialisée ou une autorité institutionnelle est nécessaire.

Si l'information critique n'existe toujours pas, une micro-expérimentation délimitée est conçue pour la produire avant un engagement plus important.

Le résultat est ensuite conservé dans la mémoire expérientielle. L'objectif n'est donc pas uniquement de produire une recommandation sur l'économie bleue, mais d'accroître la capacité du territoire à traiter les décisions suivantes.

## 11. Programme de recherche ouvert

Le premier objectif d'une publication sur GitHub n'est pas d'enfermer TLA dans une implémentation unique, mais d'ouvrir des questions suffisamment précises pour que d'autres puissent les tester, les critiquer et proposer des alternatives.

1. Comparer plusieurs implémentations simples d'AER et mesurer les arbitrages entre latence, coût en jetons, effort humain et qualité de décision.
2. Construire des ensembles de cas CAER pour étudier quelles variables contextuelles sont utiles pour **réutiliser, adapter et réexpérimenter**.
3. Comparer les technologies de compilation des connaissances : wiki, GraphRAG, graphes de connaissances ou mémoire hiérarchique.
4. Définir un schéma d'expérience minimal et ouvert, aligné autant que possible sur W3C PROV et RO-Crate, incluant explicitement les résultats nuls ou négatifs et les expériences multi-acteurs.
5. Étudier comment les mécanismes de calibration, d'abstention et de vérification peuvent éclairer AER sans rendre les coûts de contrôle disproportionnés.
6. Tester TLA sur un problème territorial limité avant toute ambition de généralisation.

Un dépôt GitHub peut organiser ces questions sous forme de documents et de tickets distincts plutôt que d'exiger que le premier article fournisse toutes les réponses.

## 12. Conclusion

TLA propose une architecture d'apprentissage territorial dans laquelle l'intelligence artificielle est utilisée non seulement pour produire des réponses, mais pour organiser l'acquisition des preuves, la réutilisation des expériences et la capitalisation de ce qui a été appris.

AER fournit une règle de proportionnalité : ne pas mobiliser plus de recherche, de calcul, d'expertise ou d'expérimentation que ne l'exige une décision, tout en évitant les décisions fondées sur des preuves insuffisantes. CAER fournit une règle de transfert : l'expérience antérieure n'est réutilisée qu'après examen des différences contextuelles susceptibles d'en modifier le résultat.

Les trois mémoires fournissent l'infrastructure de ces mécanismes : preuves documentaires, connaissances compilées et expériences du monde réel. La gouvernance humaine définit ce que le système peut faire, exige la possibilité de revenir aux preuves et maintient la responsabilité institutionnelle.

Dans cette perspective, un territoire apprenant n'est pas seulement un territoire qui utilise davantage l'IA. C'est un territoire qui sait mieux ce qu'il a déjà appris, reconnaît ce qu'il ne sait pas, choisit comment l'apprendre et réutilise l'expérience sans effacer les différences de contexte.

La prochaine étape de TLA est volontairement modeste : publier l'architecture, ouvrir AER et CAER à la critique, puis construire des implémentations simples permettant de tester si ces patrons de conception rendent effectivement certains usages territoriaux de l'IA plus rapides, plus efficaces et plus fiables.

## Déclaration relative à l'utilisation de l'intelligence artificielle

Lors de la préparation de ce manuscrit, l'auteur a utilisé ChatGPT, développé par OpenAI, comme outil d'assistance à la recherche bibliographique, à l'exploration de l'état de l'art, à la structuration, à l'analyse critique et à la rédaction. Le cadre territorial original, l'orientation de TLA, les concepts AER et CAER et les décisions relatives au contenu ont été développés sous la direction de l'auteur. L'auteur a relu et corrigé le contenu généré et assume la responsabilité du manuscrit final original.

## Licence

Ce document est mis à disposition sous licence **Creative Commons Attribution 4.0 International (CC BY 4.0)**. La réutilisation, l'adaptation et la redistribution sont autorisées à condition de créditer l'auteur et la source.

https://creativecommons.org/licenses/by/4.0/

## Références


Aamodt, A., & Plaza, E. (1994). Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches. *AI Communications, 7*(1), 39-59. https://doi.org/10.3233/AIC-1994-7104.

Bareinboim, E., & Pearl, J. (2013). Causal Transportability with Limited Experiments. *Proceedings of the AAAI Conference on Artificial Intelligence, 27*(1).

Cochran, T. O. (2026). Vector RAG vs LLM-Compiled Wiki: A Preregistered Comparison on a Small Multi-Domain Research Corpus. arXiv:2605.18490. Preprint.

Dong, Y. R., Hu, T., Hui, Z., Zhang, C., Vulic, I., Bobu, A., & Collier, N. (2026). Value of Information: A Framework for Human-Agent Communication. *Proceedings of ACL 2026*, 42879-42896. https://doi.org/10.18653/v1/2026.acl-long.1987.

March, J. G. (1991). Exploration and Exploitation in Organizational Learning. *Organization Science, 2*(1), 71-87.

Ming, H., Li, F., Wu, X., & Que, W. (2026). Retrieval as Reasoning: Self-Evolving Agent-Native Retrieval via LLM-Wiki. arXiv:2605.25480. Preprint.

Okonjo, J. (2026). Adapting regulatory sandboxes as experimentalist governance frameworks for public sector artificial intelligence experimentation. *Global Public Policy and Governance, 6*, 259-281. https://doi.org/10.1007/s43508-026-00147-x.

OECD (2026). *Digital Government Outlook 2026: From Foundations to Transformational Impact*. OECD Publishing. https://doi.org/10.1787/0496b2bc-en.

Ouassou, S., & Bakour, C. (2024). Intelligence territoriale : État de l’art théorique. *International Journal of Accounting, Finance, Auditing, Management and Economics, 5*(4), 597-613. https://doi.org/10.5281/zenodo.11077367.

Sigfrids, A., Leikas, J., Salo-Pöntinen, H., & Koskimies, E. (2023). Human-centricity in AI governance: A systemic approach. *Frontiers in Artificial Intelligence, 6*, 976887. https://doi.org/10.3389/frai.2023.976887.

W3C (2013). *PROV Model Primer*. https://www.w3.org/TR/prov-primer/.

RO-Crate Community (2026). *RO-Crate Metadata Specification 1.3*. Recommendation, 22 June 2026. https://w3id.org/ro/crate/1.3.

Tanic, É. (2026). *Martinique Territoire Intelligent*. Independently published. ISBN 979-8175326957. ASIN B0HKGKGFGD. https://www.amazon.fr/dp/B0HKGKGFGD
