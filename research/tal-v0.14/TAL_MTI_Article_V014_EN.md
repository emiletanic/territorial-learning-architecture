# What if a territory learned to become more intelligent?

[Édition française intégrale](TAL_MTI_Article_V014_FR.md) · [English PDF](https://github.com/emiletanic/territorial-learning-architecture/releases/download/tal-v0.14/TAL_MTI_article_scientifique_V014_EN_final.pdf) · [Research overview](README.md)

### Simulation-based learning (Game Learning), territorial cognitive capital, meta-learning and collective organization: an exploratory study of the Martinique Territoire Intelligent project

Émile TANIC

30 November 2026  •  Exploratory research manuscript — V0.14  •  English edition

English translation assisted by AI, based on the French V0.14 manuscript published on GitHub (tal-v0.14). Both original abstracts are retained. The 30 scientific charts retain their original French artwork without alteration; English reading keys translate their axes, legends and labels. The two architecture diagrams are localized in English. This translation has not yet been independently reviewed or approved by the author.

### Résumé — French abstract

Cet article étudie l’apprentissage territorial autonome (TAL), inspiré du projet Martinique Territoire Intelligent (MTI). Douze bancs synthétiques examinent la maîtrise de jeux, la production de capacités, le transfert, le méta-apprentissage et l’organisation de la circulation des connaissances. Les moteurs statistiques sectoriels atteignent 99,14–99,32 % de solutions exactement optimales dans des modèles fidèles, mais 26,31–41,58 % dans des modèles biaisés ; il ne s’agit pas d’un autojeu neuronal. Dans un graphe élargi, la valeur nette du seul périmètre des interventions est de 3 378,5 unités synthétiques pour P5, contre 1 042,6 pour P0, 1 333,0 pour P1 et 3 404,4 pour P4R (écart −25,9, non significatif). Des réplications sur 80 nouveaux mondes par régime confirment l’avantage cognitif du transfert et, sur vingt ans, un écart net P5−P1 de +79,70 unités en contexte apparenté, +28,21 après rupture et −54,02 sans structure commune forte. Un nouveau banc organisationnel, à méthodes, ciblage et règles de réinvestissement identiques, confronte P5 à une référence conventionnelle renforcée (P1R) et à une organisation fédérée (P1F) sur 4 000 mondes de test. Aux coûts centraux, les politiques sélectionnées privilégient l’apprentissage local ; P5 perd environ 72 unités face à P1R. Dans une sensibilité exploratoire à coûts organisationnels divisés par quatre et partage actif, P5 gagne 29,52 unités sur P1R et 7,04 sur P1F lorsque tous les problèmes ont une structure commune. Ces résultats identifient les conditions de valeur de l’apprentissage organisé ; ils ne démontrent ni la rentabilité réelle de MTI ni un effet sur le PIB.

Mots-clés : intelligence artificielle ; planification urbaine ; aménagement du territoire ; intelligence territoriale ; apprentissage par simulation ; modèles du monde ; capital cognitif ; transfert ; méta-apprentissage ; mutualisation ; Monte-Carlo ; Martinique.

### Abstract

This paper studies Territorial Autonomous Learning (TAL), inspired by the Martinique Territoire Intelligent (MTI) project. Twelve synthetic benchmarks examine game mastery, capability production, transfer, meta-learning and knowledge-sharing organization. Statistical sectoral engines achieve 99.14–99.32% exact decisions in faithfully specified models but 26.31–41.58% in biased ones; this is not neural self-play. In an expanding capability graph, net value within the simulated intervention scope is 3,378.5 synthetic units for P5 versus 1,042.6 for P0, 1,333.0 for P1 and 3,404.4 for P4R (−25.9, not statistically significant). Replications on 80 new worlds per regime confirm the cognitive advantage of transfer and, over twenty years, a P5−P1 net difference of +79.70 units in related contexts, +28.21 after structural change and −54.02 without strong common structures. A new organizational benchmark, with identical learning methods, targeting and reinvestment rules, compares P5 with a strengthened conventional reference (P1R) and a federation (P1F) on 4,000 test worlds. At central costs, selected policies favor local learning; P5 loses about 72 units relative to P1R. In an exploratory sensitivity analysis with active sharing and organizational costs reduced fourfold, P5 gains 29.52 units over P1R and 7.04 over P1F when all tasks share common structures. These findings identify conditions under which organized learning may create value, not evidence of real-world MTI profitability or GDP effects.

Keywords: artificial intelligence; urban planning; spatial planning; territorial intelligence; simulation-based learning; world models; cognitive capital; transfer; meta-learning; knowledge sharing; Monte Carlo; island development.

## Reading guide and scope of the study

This manuscript constitutes a single study whose twelve benchmarks address different questions. The initial controls explore the feasibility of producing capabilities; the later ones test learning efficiency, net value and organization at comparable cognitive power. A reading restricted to the initial results or the capability graph alone therefore cannot assess the central hypothesis. The counterexamples, replications and demanding comparators are found in particular in Sections 11–13.

| Sections / benchmarks | Question evaluated | Result to be considered alongside limitations |
| --- | --- | --- |
| 1–4 / S1 | Foundations, comparators and initial controls | Capability assets, transfer and pretraining; proxy limitations. |
| 5–6 / S2 | Sectoral learning and fixed-space decisions | Fidelity vs bias; P5 may create more gross but less net value than P3C. |
| 7–10 / S3–S7 | Graphs, interdependencies, trajectories, expertise | Frontier of possibilities; non-significant P5/P4R gap; conditional value of MIN. |
| 11.1–11.5 / S8–S9 | Cognitive productivity and resilience | Distinct measures of quality, exactness and budgets; possible negative transfer. |
| 11.6–11.10 / S10–S11 | Economics of reinvestment and selection | Positive or negative balance depending on context, price and training costs. |
| 12 / replications and S12 | Robustness, P1R and P1F comparison | 80 new worlds per regime for repeated trajectories; 4,000 S12 worlds; unfavorable main result. |
| 13–14 | Discussion, falsification and conclusions | No extrapolation to GDP; connection with future real-world experiments. |

*Reading guide — Results from different benchmarks are neither additive nor forecasts of actual development.*

Reading conventions: P0 and P1 are references without MTI infrastructure; P1R is a strengthened conventional reference, P1F an intermediate federated form, P3C/P4/P4R controls for collective architecture, and P5 a family of enriched variants. The codes do not designate systems implemented identically in all benchmarks. The final traceability table links each section to the reproducible files and procedures.

## 1. Introduction: from an assisted territory to a learning territory

Martinique is a French island territory in the Caribbean. The White Paper Et si l’IA pouvait rendre un territoire plus intelligent ? (What if AI could make a territory more intelligent?) [15, pp. 5–19] proposes making it the first demonstrator of the Intelligent and Learning Island Territory (Territoire Insulaire Intelligent et Apprenant, TIIA). Martinique Territoire Intelligent (MTI) denotes the territorial project embodying this ambition: to transform island constraints into durable capabilities, improve services and quality of life, preserve the biosphere and generate external income. AI is a cross-cutting cognitive infrastructure, not the project's ultimate purpose or a central authority.

The White Paper articulates six layers: an island development model, cross-cutting AI, a learning territory, a Self-Learning Territorial Laboratory (Laboratoire Territorial Auto-Apprenant, LTAA), distributed collective intelligence including the Martinique Intelligence Network (MIN), and a doctrine of sovereignty, frugality, reversibility and respect for living systems [15, p. 5]. Learning is cumulative when each project leaves a residual capability: a reusable method, tool, skill, protocol or body of knowledge. The open research architecture TLA (Territorial Learning Architecture) [16] extends this framework through two rules: route evidence acquisition according to need (Adaptive Evidence Routing, AER) and examine contextual differences before reusing experience (Context-Aware Experience Reuse, CAER).

A territory does not become intelligent merely because its stakeholders use artificial intelligence tools. A hundred professionals equipped with the same AI retain their skills and can each improve their methods; they do not thereby constitute a common stock of models, procedures and strategies. MTI seeks to organize that stock and make it available to stakeholders without taking over their responsibilities.

### 1.1. An additive architecture

If S₀ is the set of conventional solutions and S₁ the set accessible with individual AI, S₀ ⊆ S₁. A collective system adds further possibilities. With identical constraints and objective, the theoretical maximum over an enlarged set cannot decrease. However, a decision based on imperfect estimates and burdened by costs may yield a negative net gain. The study therefore distinguishes potential, realized gross value and net value.

### 1.2. Research questions

The question is not only whether AI tools improve current decisions: can an organized architecture acquire transferable skills, master them more rapidly and reuse them throughout the territory's development period?

In this study, the main hypothesis is that organized capability production can simultaneously improve the quality of interventions, reduce their problem-solving cost and extend future possibilities. The questions concern mastery of new games, the effect of interdependencies, shifts in the economic frontier, the marginal contribution of external expertise, learning productivity and resilience, and the specific value of organizing knowledge sharing when stakeholders have identical methods and investment rules. The separate experiments include explicit controls and negative results.

The relevant territorial counterfactual is not a static conventional system: existing actors retain their skills, cooperate, innovate and can use increasingly powerful AI. Three comparative questions must be distinguished. First, P0/P1–P5 explores the potential value of moving to MTI. Second, P3C–P4–P4R–P5 examines the marginal contribution of collective mechanisms. P4R is already a partial MTI architecture, not simply a better-equipped team. Third, S12 (Section 12) compares a strengthened conventional organization P1R, a federation P1F and territorial variants with identical algorithms, targeting and reinvestment rules. It isolates one organizational mechanism, not the value of MTI as a whole. These complementary comparisons are necessary; none on its own estimates Martinique's actual trajectory.

## 2. Architecture and learning principles

TAL (Territorial Autonomous Learning) is the experimental extension studied here. The table distinguishes the foundations of the White Paper [15, Chapters 3–9, 14–15] from the research extensions. Neither the LTAA nor the MIN constitutes an autonomous administration or a scheme for the physical return of the diaspora.

*Table 1 — Functional components of MTI.*

| Component | Function in MTI |
| --- | --- |
| MIN — Martinique Intelligence Network | LTAA micro-expertise interface: mobilize diaspora volunteers and partners on short contextualized missions, with suitable confidentiality and remuneration rules. |
| LTAA — Self-Learning Territorial Laboratory | Distributed operational engine: articulate uncertainty, choose the next micro-experiment, measure and compile findings under human oversight. |
| Knowledge compiler | Structure evidence, syntheses and experiences with their provenance; detect contradictions and obsolescence. |
| Context compiler | Identify reuse conditions, adapt or re-experiment; avoid erasing actors' specific circumstances. |
| TWM — Territorial World Model | Connect technical and economic models; simulate consequences of interventions and represent their uncertainties. |
| Generative AI / LLM (large language model) | Mobilize pretrained knowledge, generate hypotheses and code, help build models. |
| Game Learning | Learn strategies through repeated exploration of virtual environments. |
| Human governance | Define objectives, constraints, rights and validation rules; authorize real decisions. |

The territorial capability compiler, defined in Chapter 8 of the White Paper, transforms experience into documented, reusable assets: hypotheses, sources, protocols, results, errors, costs, skills, software, maintenance and replication conditions. The knowledge and context compilers specify its cognitive functions here in connection with TLA; the world model and Game Learning constitute the extensions under study.

### 2.1. Complementary knowledge assets

The evidence memory preserves sources; the compiled memory organizes knowledge; the experiential memory preserves interventions and results. The territorial graph connects actors, processes and capabilities; problem twins are used to test transferability [15, Chapters 25–26]. TAL associates executable assets with these memories: models, strategies and learning methods. Each asset must have a domain of validity, a version and evidence of performance. The production chain becomes: problem → uncertainty → micro-experiment → learning → capability → reproducible solution → value.

The AI Native principle, as understood in the White Paper, means incorporating the possibilities and limitations of AI from the design stage of a process, then choosing suitable tools; it does not mean using AI in every operation. An exact mathematical solution, an established professional procedure or a physical observation may be preferable. The LTAA organizes this selection, knowledge production and experiments; the MIN is a network for on-demand micro-missions, not a diaspora return program. The territorial world model is a federation of revisable models, not an omniscient digital twin.

## 2.2. From artificial intelligence to territorial learning

Pretrained generative models can draw on general knowledge and adapt to examples provided in context [1]. AlphaZero learns strategies through self-play in environments whose rules are available [2]. MuZero learns a representation of dynamics useful for planning [3]; Dreamer learns behaviors from imagined futures in a world model [4]. These findings inspire TAL, but demonstrate neither perfect mastery of chess nor universal optimality for a territorial system.

Transfer learning [5] makes it possible to reuse knowledge acquired on one problem for another, subject to contextual compatibility. Multi-agent models are also being explored for economic policy problems [6]. Bias in simulation models nonetheless remains a fundamental difficulty [7].

### 2.3. Transposing self-play without equating a territory with a game

The states of a territorial environment are configurations of resources, infrastructure, needs and constraints. Actions are portfolios of interventions; transitions describe their consequences; the objective is a value function or set of criteria. Unlike chess, the rules are incomplete and evolving, and collective objectives cannot always be reduced to a single score. The search for an optimum must therefore remain subject to safety, legal and service constraints.

AlphaZero was trained for approximately nine hours in chess, twelve hours in shogi and thirteen days in Go in the experiment published in 2018 [2], using substantial computing resources. It did not demonstrate that every move was optimal. The transferable principle is compression of learning time through simulation, not a universal guarantee of optimality.

### 2.4. Three distinct clocks

Computing time concerns training and virtual exploration; validation time concerns data, observations and expert checks; territorial time concerns investments, institutional changes and their consequences. The twenty years studied should represent the period during which the territory benefits from acquired capabilities, not a duration imposed on their acquisition. Some capabilities could be prepared before deployment. Others will remain dependent on lengthy or rare observations.

Preparation can precede operation: capitalize on worldwide experience, construct simulators, train specialized engines and verify their capabilities using independent data.

### 2.5. Mastery and the value of information

An operational capability is a problem-solving method whose domain of application, performance, constraints and reproducibility have been verified. In a finite problem with exact rules, an exact method can guarantee the best admissible solution. In an open environment, it must be evaluated on new cases and under contextual changes. A capability is therefore not merely an answer generated by an LLM but a reusable asset: software, model, policy, protocol or a combination of these elements.

A consultation or experiment must be justified by its expected ability to improve a decision. The expected value of information is defined as the expected improvement in the decision after observation, less acquisition and validation costs. Better prediction does not necessarily mean a better decision. A genuinely additive architecture retains a reference strategy and can reject an insufficiently validated proposal.

The Territorial Learning Return Index (Indice de Rendement d’Apprentissage Territorial, IRAT) [15, Chapter 7] compares information, public value, durable capability and transfer with costs, human time, risk and irreversibility. Its weights are the responsibility of human decision-makers; it is not a calibrated index. The LTAA can thus propose stopping or reallocating research.

The term Game Learning refers here to a process of constructing, training, validating and subsequently reusing specialized games; it does not denote a standardized algorithm. The methods actually tested are mainly statistical learning of value functions, combinatorial search, dynamic programming, active sampling and strategy memory. Meta-learning, or learning learning methods from multiple tasks, is a distinct research field [24]. The analogy with AlphaZero is thus a design inspiration, not an algorithmic identity. None of the benchmarks implements competitive neural self-play, AlphaZero-type deep network training or a test of a complete LLM compiler. Comparison with exact solvers is essential: see Section 8.1 in particular.

## 3. Cognitive capital and value creation mechanisms

Consider two students who have just obtained a scientific baccalaureate and initially have comparable levels. The first takes a university technology diploma (DUT) in hydraulics. The second follows a high-level scientific preparatory course, then studies at École polytechnique and École centrale de Paris with a specialization in hydraulics. This illustrative comparison does not prejudge the individual merits of graduates: it shows how the content, intensity and organization of a curriculum can lead to different capabilities for modeling, complex problem-solving and acquiring new know-how. Two initially comparable territories could similarly diverge if one systematically organizes its learning. Once mastered, a capability must then be reusable without repeating its entire acquisition process, subject to contextual validity.

### 3.1. Expanding the range of possibilities

Two value creation mechanisms must be distinguished. The first consists in selecting a better solution from an already accessible set. The second consists in constructing new possibilities: methods, services, resource combinations or activities made feasible by previously acquired capabilities. The optimum over an enlarged solution set cannot decrease under identical constraints and objectives, but research, validation and implementation incur costs and may fail. Net superiority therefore remains an empirical question.

A model that confronts our two graduates solely with pressure losses in a pipe for twenty years may erase the advantage of the more in-depth curriculum. To test the difference in capabilities, network, optimization, simulation, design and research problems must be introduced. Likewise, a learning territory must be able to exploit what it has acquired on new problems, rather than merely repeating the same choices more efficiently.

The space of possibilities is represented by a graph: a validated capability may be used alone, combined with others or become a prerequisite for a new capability. Access to an advanced problem depends on the assets actually available. The potential graph is common to all architectures; none receives an exclusive right to innovation. The graph actually accessible evolves with their learning. This principle constitutes a still partial operational translation of the territorial graph and problem twins proposed in the White Paper [15, Chapters 25–26].

### 3.2. Seven sources of value to distinguish

*Table 2 — Mechanisms distinguishing the architectures (functional description, not an experimental result).*

| Mechanism | P0 | P1 | P3C | P4 | P4R | P5 |
| --- | --- | --- | --- | --- | --- | --- |
| Knowledge sharing | Usual | Usual | Organized | Organized | Organized | Organized |
| Actor coordination | Existing | Existing | Strengthened | Strengthened | Strengthened | Strengthened |
| Intensive territorial Game Learning | No | Not integrated | Limited | Yes | Yes | Yes |
| External expertise | Usual | Usual | Usual | Usual | Usual | Selective MIN |
| Learning programming | Usual | Individual | Basic | Basic | Strategic | Adaptive |
| Cross-sector capability transfer | Possible | Possible | Possible | Possible | Possible | Compiled and adaptive |
| Capability production and reinvestment | Possible | Possible | Possible | Possible | Organized | Organized and meta-learned |

*P0 and P1 represent references without the MTI system (Table 6). “Usual” or “existing” means that the territory already has cooperation and knowledge capitalization mechanisms; these capabilities are not removed from the references. The difference concerns systematic organization and integration. P5 denotes an enriched research architecture, not a system already deployed; the MIN need not be activated. P5 without MIN retains the advanced cognitive functions of P5 except for this network. P1R and P1F are two distinct organizational references introduced in S12 with common learning technology and strengthened professional exchanges; they are not treated as degraded versions of P5 (Table 6 and Section 12.5).*

The comparator must remain demanding: a shared system equipped with a computing engine can also schedule its research, reinvest its gains and consult experts. P4R receives the same targeting and reinvestment rule as P5 in the expanded graph; the difference between them isolates some marginal contributions of transfer and organized expertise. However, this control does not replace a reference without territorial MTI infrastructure. S10b also tests an identical reinvestment rate for all architectures; S12 imposes a common learning engine, baseline budget, targeting and reinvestment on P1R, P1F and the territorial variants. The test thus seeks to separate organizational value from algorithmic power without assigning a higher success rate a priori.

### 3.3. Interdependencies: water, energy and logistics

In the three Martinique cases, the residual capability matters as much as the result of the first project. An anomaly detection method, for example, is not necessarily specific to water; common principles may be transferred, but network physics and safety criteria must be verified. The model targets a sequence of programs without imposing their actual order or assuming that all transfer succeeds.

*Table 3 — Examples of programs for acquiring and combining capabilities.*

| Program | New capability and opportunities opened |
| --- | --- |
| 1. Water | Loss detection, network diagnosis, predictive maintenance and intervention planning. These methods leave documented software, procedures and skills. |
| 2. Energy | Possible reuse of forecasting, network analysis and maintenance tools; new models specific to storage and electricity continuity. |
| 3. Food logistics | Reuse scheduling, forecasting and maintenance capabilities to manage stocks, equipment and cold chains. |
| 4. Cross-sector optimization | Combine energy forecasts, pumping, agricultural needs, transport and refrigeration; test synergies and trade-offs, and preserve service levels. |
| 5. External value | After local validation, offer software, training, engineering services and transferable methods to other islands; check demand and marketing costs. |

Thus, an electricity demand management capability could make it possible to shift certain pumping operations and refrigeration loads according to network and storage constraints, subject to health and service continuity requirements. Any benefit arises from combining capabilities rather than simply adding their sectoral gains. The experimental graph represents cross-sector prerequisites; it does not calculate the physical balances of these infrastructures or export revenue.

### 3.4. MIN and LTAA: learning what changes the possibilities for action

The Martinique Intelligence Network (MIN) is not merely a supplier of additional observations. In the White Paper, it enables the Self-Learning Territorial Laboratory (LTAA) to mobilize rare skills through bounded micro-missions. A contribution could provide a calculation method, protocol, code, external experience or scientific model whose existence was unknown to local teams. It could thus avoid lengthy research or make a family of solutions accessible. It may also induce negative transfer if the mechanisms of the source context are not valid in Martinique.

The Territorial Learning Return Index (IRAT) [15, Chapter 7] provides the selection framework: consider information gain, public value, durable capability and transfer prospects in relation to costs, human time, risks and irreversibility. In the following tests, two approximations are studied separately: research prioritization that takes graph descendants into account; and adaptive selection between additional research and external expertise according to their actually observed benefits. These heuristics do not constitute a complete scientific measure of IRAT.

### 3.5. Territorial cognitive capital

Romer's work on endogenous technological change [17] shows the role of knowledge as a partially non-rival factor of production; Cohen and Levinthal's absorptive capacity [18] emphasizes the dependence of external knowledge assimilation on prior knowledge; Teece et al.'s dynamic capabilities [19] account for the ability to integrate, build and reconfigure skills. Weitzman [20] formalizes growth through recombination of ideas. These theoretical results motivate the territorial cognitive capital hypothesis without demonstrating its return in Martinique.

*Table 4 — The five complementary forms of territorial capital.*

| Asset class | Content |
| --- | --- |
| Physical capital | Equipment, networks and infrastructure. |
| Human capital | Skills, qualifications, experience and know-how. |
| Information capital | Data, evidence, documented knowledge. |
| Cognitive capital | Executable models, algorithms, strategies, validated problem-solving and learning methods. |
| Organizational capital | Cooperation, processes, institutions and expertise networks. |

Cognitive capital K(t) is better represented as a set of documented, versioned and connected capabilities than as a homogeneous quantity. For the stock indicator, one may write K(t+1) = K(t) + A(t) − D(t), where A(t) represents acquisitions and revalidations and D(t) removals or losses of validity. For a candidate capability j, all its prerequisites must be available. The number of capabilities alone does not measure their value; a low-cost capability with high transfer potential may be worth more than several narrowly applicable ones. Reinvestment can increase A(t); it is not a guarantee of increasing productivity.

The capability compiler must preserve negative results, costs, reuse conditions and maintenance requirements. The sought economic loop becomes: available cognitive capital → problem-solving → validated acquisitions → combination and transfer → new possibilities → value → reinvestment. Obsolescence and maintenance costs are essential: a capability withdrawn following a contextual change must no longer be counted as immediately operational.

### 3.6. Four indicators and falsifiable hypotheses

*Table 5 — Indicators of cognitive capital progression.*

| Indicator | Experimental measure and hypothesis |
| --- | --- |
| Capability assets | Number of families meeting common validation criterion; evolution at 5, 10, 15 and 20 years. H1: accessible stock diverges in a non-saturated environment. |
| Accessible complexity | Level of problems addressed relative to all demands; demand coverage. H2: acquired capabilities unlock more complex problems. |
| Learning productivity | New validations per unit of direct learning expenditure (tests, computation, expertise, validation). H3: this productivity may increase, but must be measured, not assumed. |
| Net economic value | Gross intervention value less measured charges, annually and cumulatively. H4: additional gains exceed marginal costs. |

The four hypotheses are not equivalent. A system may construct more capabilities by spending more without becoming more productive per unit of cost. It may also improve the quality of complex decisions without immediately increasing production. The experimental program must therefore retain the four measures separately.

A fifth measure complements these four indicators: the average acquisition cost of a capability of comparable quality and complexity. Changes in cost combined with changes in net value distinguish growth through increased resources from growth through improved learning efficiency.

## 4. Methods: comparators, indicators and initial controls

The study follows a design-and-experimentation research approach. Each benchmark represents part of the TAL architecture in a controlled synthetic environment. Economic parameters and resources are common to methods within a given benchmark when the comparison targets a marginal contribution. Worlds, contexts and noise draws are paired where the program permits. Seeds, programs, raw results and reproduction instructions are provided as supplementary materials. Differences in construction between benchmarks are made explicit; their gains cannot legitimately be added together.

*Table 6 — Nomenclature of experimental architectures.*

| Code | Nature of territorial organization | Scientific function |
| --- | --- | --- |
| P0 | Human actors, conventional organization and classical tools. | Reference without AI; sectoral heuristics or models. |
| P1 | Human actors augmented by individual AI, without a collective MTI system. | Development reference without MTI. |
| P1R (S12) | Actors and AI, high-performing local learning, six professional relationships including three cross-sector; targeting and reinvestment identical to other forms. | Strengthened conventional reference; isolates common infrastructure value at equal methods. |
| P1F (S12) | Actors and AI, sharing within a sectoral federation and cross-sector professional links. | Intermediate organizational form; compares scales of sharing. |
| P3C | Human actors and AI; shared memory and knowledge, coordination. | First partial MTI architecture. |
| P4 | P3C + intensive simulation-based learning and strategy search. | Isolate Game Learning contribution. |
| P4R | P4 + strategic programming, reinvestment or calibration depending on benchmark. | Demanding organizational and algorithmic comparator. |
| P5 without MIN | P4R + advanced compilation, transfer or meta-learning. | Isolate advanced cognitive functions. |
| P5 / cautious P5 | Integrated experimental architecture, including MIN and fallback to P4R depending on benchmark. | Evaluate extensions and selective activation. |

*The codes refer to algorithmic approximations whose details vary by experiment. Fidelity comparisons (e.g., faithful P4 versus imperfect P5) are not global comparisons of the architectures. All architectures conceptually retain human intelligence and the responsibilities of stakeholders. P0/P1/P1R represent organizations without territorial MTI infrastructure, P1F an intermediate federated form, and P3C through P5 partial or integrated collective functions. The additive nature describes an architectural target, not a fully implemented inclusion in every benchmark.*

All comparators are implemented by algorithms in the synthetic benchmarks: no performance of P0, P1 or P1R constitutes a direct measurement of an actual human team. P1R and P1F are tested in S12 and are not retrospectively assigned to earlier benchmarks.

![Figure architecture](figures/figure-077-EN.png)

*Summary diagram — Additive scale of MTI functions. P0 and P1 are the starting points of this family; the P1R and P1F branches, alternative organizational forms, are detailed in Section 12 and Figure 27.*

Textual reading of the diagram: P0 (conventional organization) → P1 (+ individual AI) → P3C (+ collective organization of knowledge) → P4 (+ Game Learning) → P4R (+ strategic programming and reinvestment) → P5 without MIN (+ advanced compilation, transfer and meta-learning) → P5 (+ selective use of MIN). All stages retain the human foundation. The first two describe references without MTI; the following stages represent partial or integrated MTI architectures. The P1R (strengthened professional network) and P1F (federation) variants are not mandatory steps on this scale: they are institutional alternatives studied at identical cognitive power in S12.

The scientific objective is to compare nested architectures. If S₄R ⊆ S₅, with identical state, objective, constraints and costs, max over S₅ V(s) ≥ max over S₄R V(s). The realized result may nonetheless be lower if the choice relies on an erroneous estimate or if validation and consultation cost more. An additive architecture must retain its validated strategies, estimate the marginal benefit of extensions and be able to deactivate them. Non-regression of net value is not imposed by access to test ground truth.

### 4.1. Common criteria and statistical interpretation

Let V* denote the optimal reference value, V̂ the actual value of the proposed solution, and Vmin the lowest admissible value, computed using the synthetic ground-truth model. Regret R = V* − V̂ measures absolute loss. Exact frequency is the proportion of cases in which R is below a numerical tolerance (10⁻⁹ or 10⁻⁸ depending on the program). When V* is positive, the fraction of the optimum V̂/V* is useful; in meta-learning benchmarks, normalized quality Q = 100[1 − R/(V* − Vmin)] is used. A Q of 99% is neither a 99% exact-solution rate nor necessarily an economic value equal to 99% of V*. Means of world-level ratios may differ from the ratio of mean values. For multi-state games, the dynamic reference maximizes a cumulative value or its expectation, not necessarily every realization.

Statistical units are new problems and independent worlds; multiple measurement points for the same problem do not constitute multiple independent observations. Student's t intervals are calculated on paired differences, at world level where required by the experimental design. The initial exploratory benchmarks S1–S11 do not apply a general correction for multiple comparisons. The replications and S12 (Section 12) specify independent samples, quantiles and frequencies of superiority; a Bonferroni correction is applied to the five S12 contrasts by regime and to the six conditions in the replicated S11b aggregation. It does not cover all exploratory comparisons. The intervals do not measure uncertainty arising from calibration, economic structure or transfer to the real world. Simulated ground truth is reserved for evaluation, except where the reference is explicitly an oracle. Differences are calculated before rounding.

### 4.2. Initial controls: planning horizon

A first environment comprises two capability stocks (infrastructure, skills) and four actions (invest in either stock, produce, save). Over twenty years, 30 training runs of 600 examples and 6,000 test worlds compare a predefined rule, immediate selection, three-year planning, twenty-year planning and active acquisition. Under normal conditions, the synthetic net values are respectively 38.31, 17.30, 25.24, 57.86 and 61.37. The planning gain is real in this model, but the comparators do not yet represent a strictly additive combination of human and artificial capabilities.

### 4.3. Knowledge sharing and contextualization

A second environment introduces 100 actors in five sectors, productive capabilities and externalities. The initial comparators replaced some human rules with a poorly informed statistical estimate: individual AI could then perform worse than the conventional reference. This asymmetry motivates a fundamental correction: preserve existing methods, add proposals and evaluate their value. Undifferentiated knowledge sharing may also produce negative transfer; a shared model supplemented by individual adjustment is tested.

In the additive benchmark, 100 worlds are evaluated under four conditions (stability or structural change, similar or different actors). Each architecture retains a conventional proposal and the enriched systems add others. Composite activities are, however, reserved for AI in this test, favoring its potential. The table presents exploratory net gains; the final economic assessment will explicitly distinguish gross gains and costs.

*Table 7 — Simulated net gains by heterogeneity and contextual change.*

| Environment | Individual AI / P0 | Partial MTI / P0 |
| --- | --- | --- |
| Heterogeneity 0.2, stable | 6.4 % | 17.6 % |
| Heterogeneity 0.2, structural change | 13.4 % | 38.1 % |
| Heterogeneity 0.7, stable | 13.2 % | 23.2 % |
| Heterogeneity 0.7, structural change | 22.1 % | 42.9 % |

In the contextualization test, adding individual adjustment to the collective model improves the coordinated system's net value by 0.67% in a stable homogeneous environment, 3.49% in a disrupted homogeneous environment, 6.47% in a stable heterogeneous environment and 13.87% in a disrupted heterogeneous environment. These differences illustrate the value of the context compiler in the chosen model.

A subsequent test opens the 41 combinations of six resources to all actors and learns transitions. Five-year planning using 48 trajectories does not outperform the pooled comparator: model error and the absence of strategy memory limit search. This leads to isolating transfer learning. In a stable, homogeneous environment, the coordinated pooled comparator reaches 3,049.02 net units versus 2,889.02 for learned planning and 2,868.97 with expert consultations. The additional engine must therefore not displace a proven solution without independent validation.

### 4.4. Strategy transfer to previously unseen problems

The transfer benchmark comprises four successive decisions among four actions, yielding 256 strategies. One hundred worlds per regime, twenty successive problems and eight noisy observations per problem compare four methods with identical observation budgets: T0 learns locally; T1 reuses knowledge; T2 adds strategy memory; T3 adjusts transfer weight according to observed errors. The regimes are transferable, weakly transferable and mid-course structural change. The exhaustive optimum is reserved for evaluation.

![Figure 1](figures/figure-094-FR.png)

*Figure 1 — Mean regret before any new observation, transferable environment (100 worlds). Lower is better.*

English figure key: Y: regret before experimentation. X: period (years). Legend: Local; Knowledge; Strategies; Adaptive.

*Table 8 — Regret before new observation in the transferable regime.*

| Period | Local T0 | T1 knowledge | T2 strategies | Adaptive T3 |
| --- | --- | --- | --- | --- |
| 1–5 | 0.755 | 0.681 | 0.367 | 0.387 |
| 6–10 | 0.827 | 0.657 | 0.203 | 0.227 |
| 11–15 | 0.821 | 0.635 | 0.143 | 0.156 |
| 16–20 | 0.811 | 0.638 | 0.145 | 0.148 |

T2 strategy memory reduces initial regret from 0.367 to 0.145 between the first and final periods. At the end, regret is 82.1% lower than T0's (0.811). This is a reusable capability on a new problem, not simply memorization of an answer. Progress plateaus: the model does not demonstrate exponential growth.

### 4.5. Resistance to negative transfer

*Table 9 — Mean regret after eight observations.*

| Regime | T0 | T1 | T2 | T3 |
| --- | --- | --- | --- | --- |
| Transferable | 0.676 | 0.634 | 0.174 | 0.180 |
| Weakly transferable | 0.883 | 0.978 | 0.664 | 0.557 |
| Structural change | 0.690 | 0.723 | 0.390 | 0.348 |

After eight observations, T3 reduces regret relative to T0 in all three regimes. T1 alone may be counterproductive. The memorized action sequences are not, however, universal reasoning methods; full computing costs are not equalized.

### 4.6. Accelerating capability acquisition before deployment

The preceding benchmark limited learning to eight observations per problem. To separate computing time from territorial time, a new experiment retains the 256 strategies but trains a 24-parameter value model on repeated draws from a bank of 1,024 contexts per world. Twenty independent worlds are studied, each with 512 separate validation contexts and, for the calibrated variant, 256 synthetic calibration observations. The 20 million virtual draws therefore are not 20 million independent real situations.

*Table 10 — Effect of intensive training on strategy mastery.*

| Draws per world | Faithful: exact | Faithful: near-optimal | Biased: exact | Biased + calibration: exact |
| --- | --- | --- | --- | --- |
| 0 | 44.34 % | 49.70 % | 44.34 % | 75.68 % |
| 100 | 84.68 % | 92.24 % | 55.12 % | 79.92 % |
| 1,000 | 95.21 % | 99.50 % | 52.96 % | 79.72 % |
| 10,000 | 98.41 % | 100.00 % | 52.79 % | 79.05 % |
| 100,000 | 99.57 % | 100.00 % | 52.63 % | 79.16 % |
| 1,000,000 | 99.83 % | 100.00 % | 52.66 % | 79.09 % |

Across 10,240 validation contexts, exact solution frequency reaches 99.83% after one million draws with the faithful model; from 10,000 draws onward, all solutions are within 0.1 unit of the optimum. The biased model plateaus at 52.66% exact solutions; partial calibration reaches 79.09%. This result establishes the possibility of rapid mastery in a favorable model, without a universal guarantee. The near-optimality threshold differs from that used in the sectoral benchmarks (0.05).

### 4.7. Operational implications for MTI

The objective of the LTAA becomes parallel production of validated capabilities rather than acquiring them at the pace of territorial years. The world model can be improved using MIN and local data; intensive learning then makes it possible to explore strategies quickly. A mastered policy must be reusable at low cost, monitored and, if necessary, retrained. The computing time observed in this reduced model is not an estimate of the time needed to learn a real hydraulic network or electricity system.

## 5. Three sectoral applications to Martinique

Moving from an abstract benchmark to a territorial application requires data, physical laws and service criteria. The examples below guide three pilot projects; subsequent numerical results come from stylized models rather than network or business data.

### 5.1. Water: learning to schedule interventions

In October 2023, the Directorate for Environment, Planning and Housing (DEAL) reported estimated network efficiency of 53% [8]. Indicators from the Information System on Public Water and Sanitation Services (SISPEA) allow observation by service and year [9]. A specialized engine could learn to select and sequence leak detection, district metering, pressure regulation, renewal, storage and maintenance. EPANET [10] provides a physical environment for simulating flows, pressures and water quality. Required data include network topology, pressure and flow measurements, pipe failures, demand and costs. An initial advisory-mode pilot on an instrumented district would compare recommendations with the operator's practices; water safety and minimum pressure would remain mandatory constraints. Our benchmark does not simulate a real hydraulic network.

### 5.2. Energy: learning to manage an island system

In March 2024, Électricité de France (EDF) reported that renewables accounted for 26% of the 2023 electricity mix [11]. In an island system, storage, flexibility and security requirements must be studied together. A learning environment could combine photovoltaics, storage, demand response, efficiency, grid and dispatchable capacity. CityLearn [12] provides an example of a benchmark for energy management but is not a model of Martinique. Hourly profiles, costs, frequency and reserve constraints, availability and weather scenarios would be indispensable. A pilot would compare energy management policies over several weeks of unseen conditions, with security constraints and human supervision. Our reduced model represents neither electrical flows nor frequency.

### 5.3. Food logistics: discovering combinations

In 2022, the National Institute of Statistics and Economic Studies (Insee) measured food prices 40% higher than in mainland France [13]. The public protocol against the high cost of living describes, in particular, constraints of remoteness and scale [14]. MTI could explore order consolidation, transport, inventory, cold chains, local sourcing and logistics pooling. Required data include volumes, lead times, landed costs, shortages, losses and contractual conditions. The model should distinguish cost savings from actual pass-through to consumer prices, taking competition into account. A voluntary consolidation pilot involving a few actors would measure costs and service levels without anti-competitive exchanges of sensitive data. Our synthetic score predicts no price reduction.

In each domain, validated knowledge, models and strategies could be made available to stakeholders. Pilot results must not be transferred to another site without examining transportability conditions.

### 5.4. Training method for sectoral engines

The accompanying Python program uses NumPy and master seed 20261129. Each domain contains twenty independent parametric worlds. A binary portfolio can select at most three interventions from six, yielding 42 possibilities (including inaction). Three synthetic context variables describe pressure, local capacity and demand. The value model is a dimensionless score: V(a,x)=3 + φ(a,x)·(β+θ), where φ comprises six action variables, fifteen pairwise interactions and eighteen action–context interactions. β is a common prior fixed by domain and θ a random local normal perturbation with standard deviation 0.20. Parameters and all costs are fictitious.

In each world, the 39 unknown coefficients are estimated by ridge regression from randomly drawn portfolios and noisy observations (standard deviation 0.15). Cumulative volumes are 0, 100, 1,000, 10,000 and 100,000 experiments. The final choice maximizes the learned score over the 42 portfolios. This constitutes a form of supervised value learning through simulation, close to a contextual bandit problem; it is neither competitive self-play nor an AlphaZero-type sequential neural policy.

Three variants are evaluated: faithful model; model biased by an additional systematic perturbation (standard deviation 0.16, 0.23 or 0.34 depending on domain); biased model recalibrated with 256 independent synthetic observations and a proximity penalty of 12. Differences in bias are exploratory choices, not sectoral measurements. Each world has 256 test contexts separate from training and calibration. The 60 worlds represent six million base virtual experiments and 15,360 validation contexts. The exhaustive optimum is known only for evaluation.

### 5.5. Indicators and mastery test

Regret is the difference between the exhaustive optimal score and the selected score. The exact rate (regret below 10⁻⁹), near-optimal rate (regret at most 0.05) and mean regret are measured. Results are averaged by world. A true cross-sector transfer test is not carried out in these sectoral benchmarks: sectors share the mathematical form but learn separately.

### 5.6. Results: accelerated acquisition of capabilities

![Figure 2](figures/figure-123-FR.png)

*Figure 2 — Exact optimal-solution rate by number of virtual experiments, faithful model.*

English figure key: Y: optimal solutions (%). X: virtual experiments per world. Legend: Water; Energy; Logistics.

After 10,000 experiments, all 15,360 test contexts are solved within 0.05 unit of the optimum, inclusive. After 100,000, the exact rate reaches 99.20% in water, 99.14% in energy and 99.32% in logistics. Convergence is facilitated by the correspondence between the mathematical family of the model and that of the synthetic ground truth. Mean cumulative measured training operation time is approximately 0.05–0.09 seconds per world at 100,000 observations; these timings exclude model construction, calibration and validation and cannot be extrapolated to a real digital twin.

![Figure 3](figures/figure-126-FR.png)

*Figure 3 — Comparison of model fidelity, bias and calibration at 100,000 experiments.*

English figure key: Y: optimal solutions (%). X: water, energy, logistics. Legend: Faithful; Biased; Recalibrated.

Calibration improves the biased model but does not attain the mastery of the faithful model. In all three sectors, calibration alone at zero virtual budget is even better than calibration following intensive biased training: the prior from the contaminated simulator remains too influential. This result suggests testing a mechanism for rejecting the model and selecting the information source rather than systematically increasing computation.

*Table 11 — Exact optimal-solution rates after 100,000 virtual experiments per world.*

| Domain | Faithful model | Biased model | Biased, recalibrated |
| --- | --- | --- | --- |
| Water | 99.20 % | 41.58 % | 71.99 % |
| Energy | 99.14 % | 26.31 % | 59.43 % |
| Logistics | 99.32 % | 29.20 % | 58.85 % |

Mastery of a game is an asset: it can be acquired once and then mobilized on many problems of the same family. Six economic effects must be distinguished: optimality of solutions, speed of resolution, avoided studies and experiments, collective diffusion of the capability, combination with other games, and external valorization. These effects depend on model quality and problem repeatability; their valuation requires measured costs and a professional reference.

## 6. Economics of repeated decisions in a fixed choice space

One hundred actors (34 water, 33 energy, 33 logistics) address one annual context over twenty years. A synthetic increase in pressure occurs in year 11; it does not represent a calibrated crisis. Common learning observations are identical across scenarios, and the context is not altered by decisions. This replay measures repeated decision value, not an endogenous macroeconomic trajectory.

In the replay, P0 selects a portfolio based on the common prior, P1 adds an individual estimate, P3C adds a shared sectoral model, P4 adds a proposal from the trained biased simulator and P5 adds a recalibrated and updated proposal. All previous proposals remain available. The variants are approximations: P3C does not implement endogenous investment coordination; P5 represents neither a real MIN nor a complete LTAA. An independent noisy evaluation (standard deviation 0.12) selects among the proposals without access to their exact scores. Common annual observations are synthetic measurements of randomly drawn portfolios, not the consequences of adopted choices.

P0, P1, P3C, P4 and P5 correspond respectively to the conventional reference, individual AI, sectoral pooling, addition of an intensively trained engine, and addition of that engine with calibration. The designation partial MTI refers only to the functions actually represented; P5 does not constitute the full MTI system.

### 6.1. Gross economic results: progression and cumulative value

Benefits are first examined without deducting architecture-specific costs. They correspond to synthetic decision scores, not euros or gross domestic product. Calculations are paired over twenty groups of three worlds; the hundred actors each address one problem per year.

![Figure 4](figures/figure-137-FR.png)

*Figure 4 — Gross gain of each architecture relative to P0 by five-year period. The denominator is P0's gross value in that period.*

English figure key: Y: gross gain over P0 (%). X: period (years). Legend: Individual AI; Partial MTI; + intensive learning; + calibration.

*Table 12 — Conventional value and gross gains by five-year period.*

| Period | P0 gross | P1 gain | P3C gain | P4 gain | P5 gain |
| --- | --- | --- | --- | --- | --- |
| 1–5 | 1,990.6 | 50.6 | 200.2 | 240.1 | 261.8 |
| 6–10 | 1,988.2 | 112.8 | 267.8 | 266.7 | 267.8 |
| 11–15 | 2,241.7 | 124.4 | 238.4 | 236.8 | 237.1 |
| 16–20 | 2,247.7 | 144.4 | 234.7 | 233.1 | 233.3 |

Gross gains of P1 and P3C increase between the first and last periods. For P5, the first-period gross gain reaches 261.8 units, versus 200.2 for P3C. The marginal lead from initial training is thus concentrated at startup: P3C subsequently accumulates enough observations to catch up with P5. It would be erroneous to present this experiment as proof of sustained economic divergence due to Game Learning.

### 6.2. Cumulative gross gains at 5, 10, 15 and 20 years

*Table 13 — Cumulative gross gains over P0.*

| Horizon | P1 | P3C | P4 | P5 |
| --- | --- | --- | --- | --- |
| 5 years | 50.6 | 200.2 | 240.1 | 261.8 |
| 10 years | 163.4 | 468.1 | 506.8 | 529.7 |
| 15 years | 287.7 | 706.5 | 743.5 | 766.7 |
| 20 years | 432.1 | 941.1 | 976.6 | 1,000.1 |

### 6.3. Total gross value and relative gains

*Table 14 — Total gross value and comparison with P0.*

| Architecture | Gross value | Gross gain over P0 | Gain (%) |
| --- | --- | --- | --- |
| P0 | 8,468.2 | 0.0 | 0.00 % |
| P1 | 8,900.3 | 432.1 | 5.10 % |
| P3C | 9,409.3 | 941.1 | 11.11 % |
| P4 | 9,444.8 | 976.6 | 11.53 % |
| P5 | 9,468.3 | 1,000.1 | 11.81 % |

These initial benchmarks show distinct mechanisms, not all of which are included in the replay. Cross-sector transfer and reallocation of learning resources are therefore studied in a second economic experiment with a capability graph (Sections 14–18).

The fixed-choice replay cannot resolve the central question. P5 has a cumulative gross advantage of 61.6 units over P3C after five years, then 59.0 after twenty years. This plateau is consistent with a system whose knowledge of existing problems eventually converges. It does not by itself refute the hypothesis of cumulative capability production. It requires testing that hypothesis in an environment where problem categories, methods and possibilities for action are renewed.

### 6.4. Cost estimates and initial net assessment

Replay costs are experimental assumptions. Annual fixed charges per actor are 0, 0.015, 0.025, 0.035 and 0.045 units for P0 through P5. Each distinct additional proposal costs 0.05 unit. The P0 reference has zero incremental cost, not zero actual operating cost. Expenditure on model construction and maintenance, training, calibration, MIN and governance is not separately quantified. Converting these synthetic amounts into euros would be misleading.

The table brings together the results of the same economic experiment. Costs are synthetic estimates based on fixed charges and the number of proposals evaluated, not a budget for the real MTI. Gross and net gains are calculated relative to P0.

*Table 15 — Additional gains and costs over twenty years, fixed space.*

| System | Gross gain | Fixed charge | Tests | Total cost | Net gain | Net gain % |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.00 % |
| P1 | 432.1 | 30.0 | 54.2 | 84.2 | 347.9 | 4.11 % |
| P3C | 941.1 | 50.0 | 117.3 | 167.3 | 773.8 | 9.14 % |
| P4 | 976.6 | 70.0 | 176.8 | 246.8 | 729.8 | 8.62 % |
| P5 | 1,000.1 | 90.0 | 190.9 | 280.9 | 719.2 | 8.49 % |

P5 produces 1,000.1 additional gross units relative to P0; after 280.9 units of costs, the net gain is 719.2. P3C obtains a net gain of 773.8. The marginal P5−P3C cost (113.54) exceeds the marginal gross gain (58.94). With unchanged gross performance, P5's total cost must be below 226.3 units to exceed P3C, a reduction of 19.4% (or about 48% of the marginal cost). The exploratory 95% confidence interval for the P5−P3C net difference is [−68.62; −40.59]; it does not cover structural model uncertainty.

![Figure 5](figures/figure-152-FR.png)

*Figure 5 — Breakdown of cumulative gains and costs over twenty years.*

English figure key: Y: synthetic units. Legend: Gross gain; Additional cost; Net gain.

### 6.5. Three denominators, three interpretations of gains

Let V₀ be the conventional system's total value (8,468.19 units), Vᵢ the gross value of architecture i and Cᵢ its additional cost. Gross gain Gᵢ = Vᵢ − V₀; net gain Nᵢ = Gᵢ − Cᵢ. The increase in total net value over P0 is 100 × Nᵢ / V₀. To compare additional value attributable to the architectures, calculate 100 × (Gᵢ / G₁ − 1) before costs and 100 × (Nᵢ / N₁ − 1) after costs. These latter ratios are not total production growth rates.

For P5: (9,187.4 − 8,468.2) / 8,468.2 = 8.49%; (1,000.1 − 432.1) / 432.1 = 131.4%; (719.2 − 347.9) / 347.9 = 106.7%. P5 therefore produces about 2.07 times the net additional value of P1. By contrast, P5's total net value exceeds P1's by 4.21%. P0's additional value is zero: no ratio of additional value over P0 can be calculated.

*Table 16 — Comparison of additional value using different denominators.*

| System | Total net value / P0 | Gross increment / P1 | Net increment / P1 |
| --- | --- | --- | --- |
| P1 | 4.11 % | 0.0 % | 0.0 % |
| P3C | 9.14 % | 117.8 % | 122.4 % |
| P4 | 8.62 % | 126.0 % | 109.8 % |
| P5 | 8.49 % | 131.4 % | 106.7 % |

![Figure 6](figures/figure-158-FR.png)

*Figure 6 — Indices of additional value over P0 before and after costs; P1 = 100 for each series.*

English figure key: Y: index (P1 = 100). Legend: Additional gross gain; Additional net gain.

Comparing increments is useful for isolating the relative contribution of organization, but its magnitude depends on P1's reference increment. It must always be published alongside absolute amounts and the gain relative to total value.

### 6.6. Learning as investment and resource savings

The White Paper [15, Chapters 7–8, 14] already establishes the principle of learning returns and residual capability. An acquired capability is an investment: it entails construction, training, validation, documentation and maintenance costs. But it can avoid repeated studies, consultations, computation and trials, or shorten their duration. The value of better decisions and resource savings are two distinct effects. The same gain must not be counted twice.

### 6.6.1. Observation savings at comparable quality

*Table 17 — Transfer budget required to match local regret after eight observations.*

| Regime | T0: regret after 8 | T3: observations | T3: regret | Avoidable observations |
| --- | --- | --- | --- | --- |
| Transferable | 0.676 | 0 | 0.230 | 8 |
| Weakly transferable | 0.883 | 2 | 0.840 | 6 |
| Structural change | 0.690 | 0 | 0.522 | 8 |

The figures are recalculated from the transfer benchmark's 96,000 records (100 worlds per regime, 20 problems, four architectures and four checkpoints). The quality threshold is T0's mean regret after eight observations; the first T3 checkpoint with a mean at least as good is retained. In the transferable regime, T2 also obtains 0.215 without observation versus 0.676 for T0 after eight. This suggests potential savings of eight observations per new problem. It does not prove that stopping on an individual problem is safe: the threshold is based on test averages, not an operational stopping mechanism.

At unit observation cost c, potential gross savings are (8 − n) × c per problem. For 100 problems of the same family, with c = 0.05 unit for illustration, eight avoidable observations represent 40 units; four represent 20; two represent 10. This calculation is independent of the economic replay: none of these amounts is directly added to its gains.

### 6.6.2. Full costs and reuse

For a validated capability and N comparable uses, net savings are E = N × (c₀ − cᵣ) − A − M, where c₀ is the cost of solving without reuse, cᵣ the residual cost of reuse and checking, A the additional initial acquisition cost and M cumulative maintenance. The break-even threshold is N > (A + M)/(c₀ − cᵣ), if c₀ > cᵣ. The formula assumes comparable quality. Time savings become financial savings only if resources are actually freed or reallocated to a valued activity.

Sectoral example: in water, reusing a prioritization model may avoid rebuilding a study; in energy, a validated policy can limit new tuning searches; in logistics, inventory and pooling models can be reused. Safety checks, local calibration and data protection remain necessary. The LTAA's shadow mode must measure these costs and quality before generalization.

### 6.7. Accounting application to the twenty-year replay

Replay files contain the number of additional proposals evaluated by year, world and architecture. Each evaluation costs 0.05 unit. We construct an explicit reuse scenario: a fraction rᵢ of evaluations can be replaced by a less costly check, with unchanged quality and decisions. The rate grows linearly from the first to the fifth year, then remains stable: rᵢ(t) = rᵢ × min(t/5, 1). The residual check costs 20% of the full test. Values are illustrative assumptions, not measured rates. P1 and P3C also benefit from reuse; P0 retains its existing practices, whose common cost is not observed in the file.

*Table 18 — Reuse accounting assumptions, fixed space.*

| System | Tests over 20 years (mean) | Final rate rᵢ | Acquisition A | Annual maintenance |
| --- | --- | --- | --- | --- |
| P0 | 0.0 | 0 % | 0.0 | 0.0 |
| P1 | 1,083.7 | 10 % | 2.0 | 0.1 |
| P3C | 2,346.5 | 25 % | 6.0 | 0.3 |
| P4 | 3,536.4 | 50 % | 12.0 | 0.5 |
| P5 | 3,817.3 | 65 % | 16.0 | 0.7 |

Existing fixed charges and all gross gains are retained. Only the costs of additional evaluations are reduced; the acquisition and maintenance costs added here represent a residual extra cost of the reuse system not covered by existing charges. This prudent convention must be checked through real accounting. Gross savings Sᵢ = Σₜ 0.05 × testsᵢ(t) × rᵢ(t) × 0.8; net savings Eᵢ = Sᵢ − Aᵢ − 20mᵢ. The sums are undiscounted, in the same synthetic units.

*Table 19 — Savings and revised costs, accounting scenario.*

| System | Gross saving | Acquisition + maintenance | Net saving | Revised cost |
| --- | --- | --- | --- | --- |
| P0 | 0.0 | 0.0 | 0.0 | 0.0 |
| P1 | 4.2 | 4.0 | 0.2 | 84.0 |
| P3C | 22.2 | 12.0 | 10.2 | 157.1 |
| P4 | 65.1 | 22.0 | 43.1 | 203.7 |
| P5 | 90.2 | 30.0 | 60.2 | 220.7 |

Savings are limited to evaluations actually accounted for. No additional production gain, external study saving or export revenue is attributed. Common conventional costs are not deducted; the comparison therefore does not measure MTI's full savings potential. Maintaining gross value after test substitution is a conditional assumption that must be tested with a new decision algorithm and independent validation.

### 6.8. Sensitivity and break-even conditions

Before reuse, P5 is 54.6 net units behind P3C. To reverse this ranking, its net savings must exceed P3C's by 54.6 units. With the above assumptions for P3C and P5's residual costs, P5's final reuse rate must exceed 68.3% of all additional evaluations under the accounting convention. This condition is not an estimate of the attainable rate.

*Table 20 — Sensitivity of net gain to reuse rates.*

| Assumption | P1 net | P3C net | P4 net | P5 net |
| --- | --- | --- | --- | --- |
| No reuse | 343.9 | 761.8 | 707.8 | 689.2 |
| Half the rates | 346.0 | 772.9 | 740.4 | 734.3 |
| Central scenario | 348.1 | 784.0 | 773.0 | 779.4 |
| Rates increased by 50% (cap 100%) | 350.2 | 795.1 | 805.5 | 824.5 |

In the first row, residual costs are incurred but no reuse occurs; the replay without the additional system remains the reference for the initial net assessment (Section 6.4). Scenarios share the same gross gains and fixed costs. Sensitivity shows that learning savings must not be equated with a certain benefit. Shadow-mode validation will measure admissible reuse rates, checking costs, quality losses and maintenance costs.

### 6.9. Assessment of the reuse accounting scenario

*Table 21 — Assessment of the reuse accounting scenario.*

| System | Gross gain | Initial costs | Gross saving | New costs | Revised net gain |
| --- | --- | --- | --- | --- | --- |
| P0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| P1 | 432.1 | 84.2 | 4.2 | 4.0 | 348.1 |
| P3C | 941.1 | 167.3 | 22.2 | 12.0 | 784.0 |
| P4 | 976.6 | 246.8 | 65.1 | 22.0 | 773.0 |
| P5 | 1,000.1 | 280.9 | 90.2 | 30.0 | 779.4 |

Revised net gain is gross gain minus replay costs, plus gross evaluation savings, minus new acquisition and maintenance costs. Savings are therefore visible separately from production gains.

![Figure 7](figures/figure-183-FR.png)

*Figure 7 — Accounting effect of learning savings, with unchanged gross value. Uncalibrated assumptions.*

English figure key: Y: net gain over P0 (units). Legend: Initial replay; Reuse scenario.

In this first accounting scenario, P5 obtains 779.4 units of net gain, i.e., 9.20% additional total value over P0 and 123.9% additional net value relative to P1. P3C retains a slight net advantage. The result motivates construction of a cumulative-capability environment without prejudging actual costs or benefits in euros.

This result highlights a limitation of the fixed space. With the same 42 portfolios and common feeding of models with exogenous observations, the shared comparator can catch up with much of the initial advantage. Performance does not yet measure an expansion of the range of accessible problems. A learning territorial architecture must be able to acquire new capabilities that affect future choices.

## 7. Cumulative capability production: a prerequisite graph

Two experiments were performed on synthetic territories with 100 demands per year over twenty years, spread across three stylized sectors. A graph of 60 families, liable to saturate, is compared with a graph of 360 families. Each world has its own parameters, values and demands; within a regime, the same worlds and exogenous demands are used for all architectures. The two graphs differ not only in size: the second uses a more demanding sectoral contextual regression, noisy reuse checking, validation with four observations and adaptive transfer reorientation. They are thus two complementary benchmarks, not an ablation isolating family count alone.

### 7.1. The graph and choices

In the expanded graph, 72 families are open initially; four additional waves appear every three years. Each advanced family requires two capabilities from the preceding level: one in the same sector, the other in another sector. Families and their potential characteristics are common to all. The eight strategies per family include a reference option of zero incremental gain. Strategies are described by six features, including a constant; the features of derived families partly inherit features from both parents. Advantage is not built into P5's strategy values: economic parameters and errors are common across architectures.

The true value of a synthetic strategy is a linear function of features, common and sectoral coefficients, and a residual component. Coefficients are drawn randomly. The virtual model uses biased coefficients and its own component; systems can access true value only through a noisy observation during a test or check. The evaluation system computes gains and regret from latent values. If prerequisites are missing, the demand remains without additional intervention, but the conventional zero-incremental-gain solution remains accessible. This strict prerequisite assumption represents strong dependence and may amplify differences between organizations.

### 7.2. Architectures compared

*Table 22 — Operational definition of architectures in the capability graph.*

| Architecture | Mechanisms represented |
| --- | --- |
| P0 | Ten communities of ten actors; local sectoral memory and regression; basic search. |
| P1 | P0 + priorities estimated from simple simulations (8 virtual observations per strategy, in analytical form). |
| P3C | Sectoral memory and regression pooled across all actors, basic search. |
| P4 | P3C + virtual model (64 virtual observations per strategy, in analytical form) and sectoral correction from observations. |
| Strengthened P4 | P4 + same prerequisite targeting and reinvestment rule as P5. |
| P5 | Strengthened P4 + adaptive cross-sector transfer and one annual expert micro-mission. |
| Ablations | P5 without MIN, without cross-sector transfer, without reinvestment, without research targeting. |

Virtual observations are represented by a Gaussian mean whose dispersion decreases with the inverse square root of the number of observations; this is not timed neural-network training. Statistical models are fitted sequentially from observations. For P5, the relative weight of a cross-sector pooled model is revised by comparing its prediction errors with those of the sectoral model on successive observations. MIN provides a noisy estimate of a correction coefficient for the virtual model; this expertise is not counted as operational validation.

All architectures have a baseline budget of 25 research tests per year in addition to demands. Simple targeting prioritizes observed demand and proximity to validation. Advanced targeting adds the number of descendants of the candidate family. Reinvestment allocates 15% of the previous year's positive net value to additional tests, capped at 30 tests per year (the rule reserves 0.18 unit per test). Tests actually performed are charged. Strengthened P4 and P5 resources follow the same rule but are not exactly identical because previous results differ. The ablation without reinvestment retains the baseline budget.

### 7.3. Validation, reuse and obsolescence

A capability satisfies the validation criterion when the strategy estimated to be best has undergone at least four local observations and their mean exceeds 0.25 unit. It is then reusable with a less costly but noisier check. A mean result that becomes too low can trigger withdrawal. In the structural-change regime, in year eleven, mechanisms in certain sectors and levels change; a common alert invalidates affected families and triggers reassessment. Capabilities are not guaranteed optimal: a positive validation criterion is not proof of optimality, and quality is also measured by regret and near-optimality rate.

*Table 23 — Cost assumptions in the expanded graph.*

| Charge | Synthetic assumption |
| --- | --- |
| Full test | 0.15 unit per observation; same cost for all. |
| Reuse check | 0.03 unit (20% of full test), with increased noise. |
| Virtual simulation | 0.02 + 0.0008 × number of observations per strategy, charged when the family opens. |
| Expert mission | 0.25 unit per year and territory, for relevant variants. |
| Validation and documentation | 0.08 unit per validation event. |
| Maintenance | 0.008 unit per available family per year, per memory. |
| Sharing / coordination | 0.65 unit per year for pooled architectures. |

These costs are conventionally estimated in synthetic units; they have no determined euro equivalent. Common conventional operating costs and the value of conventional activity outside the interventions studied are not represented. All published values are undiscounted. No export revenue or macroeconomic multiplier is added.

### 7.4. Regimes, statistical units and reproducibility

The 60-family graph is tested across three regimes (central, weak transfer, strongly biased model), 40 worlds and nine architectures, yielding 1,080 trajectories and 21,600 annual records. The 360-family graph is tested across four regimes (central, faithful model, weak transfer and structural change), 40 worlds and ten architectures, yielding 1,600 trajectories and 32,000 annual records. Experiments use matched worlds across architectures, and regimes partly share draws: they do not constitute that many additional independent samples. The 95% intervals are computed on paired differences across the 40 worlds in each regime using Student's t interval. They are exploratory, uncorrected for multiple comparisons, and do not cover structural or calibration uncertainty.

### 7.5. Results: divergence of capabilities and performance

![Figure 8](figures/figure-203-FR.png)

*Figure 8 — Mean stock of validated capabilities: small-family benchmark and expanded benchmark. Central regime, 40 worlds per benchmark. The two benchmarks' parameters also differ on other dimensions.*

English figure key: Panels: graph of 60 families; graph of 360 families. Y: validated families. X: territorial year.

In the 60-family graph, P3C, P4 and P5 reach respectively 59.6, 59.6 and 59.5 families after twenty years: their available assets are almost saturated. In the expanded graph, the gap between P5 and P3C grows over time. A set of potential families remains unvalidated after twenty years, some not yet accessible because prerequisites are missing. The experiment establishes divergence in the second setup and illustrates the need to avoid a benchmark in which the object of learning is exhausted too quickly.

*Table 24 — Mean stock of validated capabilities, 360-family graph.*

| Year | P3C | P4 | Strengthened P4 | P5 | P5 / P3C |
| --- | --- | --- | --- | --- | --- |
| 5 | 74.2 | 77.1 | 102.0 | 101.8 | +37.2 % |
| 10 | 124.9 | 128.3 | 180.4 | 179.3 | +43.6 % |
| 15 | 165.4 | 168.2 | 246.9 | 242.9 | +46.9 % |
| 20 | 201.1 | 201.5 | 308.5 | 303.7 | +51.0 % |

After twenty years, P5 has approximately 304 validated families versus 201 for P3C and P4, but strengthened P4 has about 309. Thus the 51% P5/P3C stock gap mainly results from targeted learning and reinvestment. Validation here is an event meeting the program's statistical threshold, not the equivalent of a certified professional skill.

![Figure 9](figures/figure-208-FR.png)

*Figure 9 — Four cognitive capital indicators in the central regime. Productivity is the ratio of the number of validations (including revalidations) to direct costs of tests, simulation, expertise and validation. Net values and productivity are averaged over five years.*

English figure key: Panels: stock of capabilities (validated families); accessible complexity (demand level, 0–4); direct learning productivity (validations per unit of cost); mean annual net value (units/year). X: year / end of period. P4 renforcé = strengthened P4.

In the final year, complexity level per demand rises from 0.77 for P3C to 1.72 for P5. Over twenty years, P3C addresses 1,403.8 of 2,000 demands, P4 1,419.8 and P5 1,796.9; strengthened P4 addresses 1,806.3. Economic advantage therefore arises not only from choosing better among existing strategies, but also from increased coverage of accessible problems. Unaddressed demands retain their conventional solution, whose common value is not counted.

The hypothesis of increasing learning productivity is not, however, confirmed. For P5, the ratio of validations to direct expenditure is approximately 1.01, 1.03, 0.96 and 0.99 over the four five-year periods. It is below P3C's from the second period onwards. A substantial part of the stock increase thus comes from the volume of research financed, not a demonstrated improvement in the number of capabilities produced per unit of cost. The greater complexity of acquisitions might explain this result; a metric weighted by difficulty and quality remains to be constructed.

### 7.6. Divergence of economic value

![Figure 10](figures/figure-213-FR.png)

*Figure 10 — Cumulative net advantage of P5 over P3C, P4 and strengthened P4. Synthetic units, central regime.*

English figure key: Y: cumulative net difference (units). X: year. P4 renforcé = strengthened P4.

*Table 25 — Gross and net difference of P5 over P3C by period.*

| Period | Gross difference P5−P3C | Net difference P5−P3C | Cumulative net difference |
| --- | --- | --- | --- |
| 1–5 | 113.9 | 83.2 | 83.2 |
| 6–10 | 200.1 | 162.0 | 245.2 |
| 11–15 | 222.3 | 183.6 | 428.7 |
| 16–20 | 256.6 | 218.4 | 647.1 |

The P5−P3C net difference grows from 83.2 units in the first five years to 218.4 units in the last five years and reaches 647.1 cumulative units. This result is very different from the plateau observed in the fixed-space replay. The trajectory is not exponential, however: annual value fluctuates with waves of new problems, validation and research costs. Strengthened P4 follows a trajectory close to P5.

### 7.7. Attribution of gains and robustness

![Figure 11](figures/figure-218-FR.png)

*Figure 11 — Differences in cumulative net value, P5 minus comparator, central regime. Paired 95% Student's t intervals over 40 worlds, without multiplicity correction.*

English figure key: Comparators: P3C; P4; strengthened P4; without reinvestment; without selection; without MIN (calibration); without transfer. X: P5 net value minus comparator (units).

Removing reinvestment reduces P5's mean net value by 434.3 units (95% CI: 361.7–506.9); removing research targeting reduces it by 167.0 units (125.2–208.8). Removing the calibration micro-mission, by contrast, increases the mean by 16.0 units, with an interval spanning zero; removing adaptive transfer increases it by 12.2 units, also with an interval spanning zero. The last two mechanisms therefore do not demonstrate a benefit of their own here. Ablations are conditional on the presence of the other components; their effects are not additive.

*Table 26 — Comparison of P5 with other architectures by regime.*

| Regime | P5/P3C | P5/P4 | P5/strengthened P4 | CI P5−strengthened P4 |
| --- | --- | --- | --- | --- |
| Central | +23.7 % | +22.7 % | −0.8 % | [-82.0 ; 30.0] |
| Faithful model | +26.1 % | +22.2 % | +0.2 % | [-34.3 ; 44.9] |
| Weak transfer | +24.4 % | +23.1 % | +0.9 % | [-15.3 ; 85.1] |
| Structural change | +28.7 % | +27.0 % | +0.1 % | [-37.1 ; 44.0] |

P5 outperforms P3C and P4 in all four regimes, but its difference from strengthened P4 remains compatible with zero in every case. Targeted research and reinvestment must therefore be considered mechanisms in their own right, not a premium automatically attributed to MIN or transfer. A difference in architecture does not suffice to demonstrate a difference in performance. This motivates an independent test of MIN as a source of methods.

### 7.8. Problem-solving savings and reuse quality

The assessment of the 360-family graph now makes it possible to account for reuse savings based on uses actually performed by the program, rather than an exogenous reuse rate. Maintenance, tests, checks, computing, expertise and coordination are charged separately. Additional research expenditure is included in full tests; it must not be deducted a second time.

*Table 27 — Reuses and conditional problem-solving savings over twenty years.*

| Architecture | Reuses | Conditional gross saving | Cost without reuse* | Observed cost | Near optimum** |
| --- | --- | --- | --- | --- | --- |
| P0 | 26.7 | 3.2 | 209.2 | 206.0 | 80.1 % |
| P1 | 34.8 | 4.2 | 226.0 | 221.8 | 80.2 % |
| P3C | 829.4 | 99.5 | 334.2 | 234.6 | 90.1 % |
| P4 | 856.1 | 102.7 | 352.7 | 250.0 | 86.2 % |
| Strengthened P4 | 1,191.1 | 142.9 | 520.1 | 377.1 | 86.5 % |
| P5 | 1,184.5 | 142.1 | 522.6 | 380.5 | 86.8 % |

** Accounting counterfactual with unchanged demands addressed and decisions: each reuse check is replaced by a full test. ** Fraction of reuses whose value is within 0.10 unit of the actual synthetic optimum.*

P5 performs 1,184.4 capability uses through reuse over twenty years, compared with 829.4 for P3C and 856.1 for P4. A check costs 0.03 unit rather than 0.15 for a full test: P5's conditional gross saving is 1,184.45 × 0.12 = 142.13 units, compared with 99.53 for P3C. Relative savings on repeated problem-solving tests are therefore tied to actual uses rather than an imposed percentage. P5 performs more research and incurs a higher overall cost; these savings do not imply a reduction in total cost.

The 522.60-unit counterfactual cost without reuse for P5 is an accounting calculation: it does not simulate what the system would have decided if it had repeated all tests. Solution quality is not identical by construction. Approximately 86.8% of P5 reuses are close to the optimum, compared with 90.1% for P3C, on demands of different compositions and complexities. A non-inferiority study on identical tasks remains necessary. The 142.13 units are therefore not a certain net benefit and are not added to net value: the less costly checks are already included in observed expenditure.

### 7.9. Estimated costs by category

*Table 28 — Breakdown of expanded-graph charges by architecture.*

| System | Tests | Checks | Computing | MIN | Validation | Maint. | Coord. | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | 188.5 | 0.8 | 0.0 | 0.0 | 9.0 | 7.7 | 0.0 | 206.0 |
| P1 | 187.5 | 1.0 | 13.3 | 0.0 | 10.4 | 9.6 | 0.0 | 221.8 |
| P3C | 161.2 | 24.9 | 0.0 | 0.0 | 16.1 | 19.5 | 13.0 | 234.6 |
| P4 | 159.5 | 25.7 | 15.7 | 0.0 | 16.1 | 19.9 | 13.0 | 250.0 |
| Strengthened P4 | 252.1 | 35.7 | 22.9 | 0.0 | 24.7 | 28.7 | 13.0 | 377.1 |
| P5 | 251.6 | 35.5 | 22.6 | 5.0 | 24.3 | 28.4 | 13.0 | 380.5 |

P5's progression entails increased direct research and validation expenditure: its full tests represent 251.6 units, compared with 161.2 for P3C. It also incurs 22.6 units of simulation, 5.0 of expertise, 24.3 of validation, 28.4 of maintenance and 13.0 of coordination, as well as 35.5 of checks. This structure reflects only the items included in the simulator. It is not a cost estimate for MTI.

### 7.10. Denominators and break-even thresholds

Let B(i) denote the synthetic gross value of interventions and C(i) their total cost; V(i) = B(i) − C(i). Additional net gain over the reference is N(i) = V(i) − V(0). Three comparisons must remain distinct: the rate of change of net value within the scope V(i)/V(0) − 1; the rate of change of this value relative to another architecture V(i)/V(j) − 1; and the ratio of increments N(i)/N(1) − 1. Ratios are published alongside absolute amounts. The total conventional value of the economy is not included in the graph: these ratios are results on synthetic interventions, not territorial growth rates.

In the central regime, P5 produces 2,335.9 more net units than P0, compared with 290.4 for P1. The ratio of increments is 8.04, or +704.4%; it is amplified by comparator P1's small increment. Within the same scope, P5's net value exceeds P3C's by 23.7% and P4's by 22.7%. It is 0.8% below strengthened P4's, a non-significant difference. The P5/P0 result, +224.0%, must especially not be interpreted as a GDP increase: the common base of conventional activity is omitted.

P5's marginal gross gain over P3C is 792.9 units; the marginal additional cost is 145.8, yielding a marginal net gain of 647.1. With unchanged gross performance, P5's total cost could reach approximately 1,027.6 units before its advantage over P3C vanished. By contrast, to match strengthened P4, P5 would have to reduce costs by approximately 26.0 units or increase its gross value by the same amount. This break-even analysis is not a new simulation and does not imply that the cost reduction is feasible.

### 7.11. Comparative assessment over twenty years

![Figure 12](figures/figure-237-FR.png)

*Figure 12 — Gross value of interventions broken down into estimated costs and net value, central regime of the expanded graph.*

English figure key: Y: gross value broken down (units). Legend: Net value; Estimated costs. P4 renforcé = strengthened P4.

*Table 29 — Economic assessment of the expanded graph in the central regime.*

| Architecture | Gross value | Estimated costs | Net value | Net increment / P0 | Multiple of P1 increment |
| --- | --- | --- | --- | --- | --- |
| P0 | 1,248.6 | 206.0 | 1,042.6 | 0.0 | Ref. |
| P1 | 1,554.8 | 221.8 | 1,333.0 | 290.4 | 1.00 |
| P3C | 2,966.0 | 234.6 | 2,731.4 | 1,688.8 | 5.82 |
| P4 | 3,003.4 | 250.0 | 2,753.4 | 1,710.8 | 5.89 |
| Strengthened P4 | 3,781.6 | 377.1 | 3,404.4 | 2,361.8 | 8.13 |
| P5 | 3,758.9 | 380.5 | 3,378.5 | 2,335.9 | 8.04 |

This is the assessment for the expanded graph, distinct from the fixed-space replay and the external-proposal benchmark. Costs and savings are counted once. Capability production, transfer and coordination benefits are represented in stylized form, without a macroeconomic investment assessment, external revenue or financial discounting. The three experiments are not added together.

The P5–P4R difference in the central regime remains negative, but its interval spans zero. Strategic programming and reinvestment are the two principal attribution factors observed in this benchmark. They already make P4R an advanced architecture and explain why the P5/P4R comparison must not be confused with the territorial comparison without/with MTI. The specific advantage of compilation, transfer and external expertise must be measured separately.

## 8. Cross-sector governance: does complexity amplify the advantage?

The territorial optimum is generally not the sum of sectoral optima. A pumping decision can change electricity demand, agricultural costs and the continuity of other services. A logistics decision can affect cold storage, energy demand and food distribution. For ten sectors, 45 bilateral interactions are possible; ten options per sector yield 10¹⁰ combinations. Difficulty, however, is not solely due to the number of combinations: some cost structures decompose and permit highly efficient exact methods. Two benchmarks therefore distinguish combinatorial size from interaction intensity.

### 8.1. First control: large size, simplified structure

The first benchmark comprises five sizes (3, 5, 7 or 10 sectors and 5 or 10 options per sector), two interaction intensities, twelve worlds per configuration and ten contexts per world, totaling 1,200 contexts. Bilinear interactions are organized in two cliques connected by an edge, with at most 21 coefficients. The exact optimum is computed by conditioning on the endpoints of the bridge; fifteen smaller cases are checked by enumeration. P0 knows only direct benefits, P1 exploits some interactions, and P3C learns a model with 80 synthetic field observations and local search. An exact classical optimizer uses the same information as P3C. Faithful P4 learns from 10,000 virtual observations of a correctly specified model; biased variants explore budgets from 100 to 100,000 observations.

![Figure 13](figures/figure-246-FR.png)

*Figure 13 — Mean fraction of optimal value by size of choice space, strong-interdependence regime. The five sizes use twelve worlds and ten contexts per world. The “Exact classical” comparator optimizes the model learned from P3C's information.*

English figure key: Y: value / optimum (%). X: sectors × options. Classique exact = exact classical optimizer; P4 fidèle = faithful P4.

*Table 30 — Control with ten sectors and ten options, strong interactions.*

| Method | Fraction of optimal value | Exact frequency |
| --- | --- | --- |
| P0 | 71.30 % | 0.00 % |
| P1 | 83.57 % | 1.67 % |
| P3C | 98.61 % | 35.00 % |
| Exact classical | 99.50 % | 44.17 % |
| Faithful P4 | 100.00 % | 95.83 % |

P0 captures 71.30% of optimal value in the largest problem; P3C reaches 98.61% and the exact classical optimizer 99.50%. The trained faithful model reaches 99.9965% of optimal value but only 95.83% exactly optimal solutions. Combinatorial volume alone cannot isolate a Game Learning advantage: a well-informed model and exact algorithm can efficiently exploit a simple mathematical structure.

### 8.2. Second benchmark: dense interactions and cross-effects

The second environment comprises ten sectors, three options per sector including inaction (59,049 portfolios), 45 bilateral interactions, ten triple interactions and 260 coefficients. Interaction values depend on each sector's specific choices. Three intensities (0.25, 1.50, 2.50) are tested on six worlds and twenty contexts per world, then on six new worlds per intensity. Size was reduced from the initial plan to fit computing resources. P3C learns from 80 field observations and optimizes its model exactly. P4 learns from virtual observations of a biased model; faithful P4 has 100,000 correctly specified virtual observations. The recalibrated variant adds 80 local observations; P5 adds noisy expert information on 25% of coefficients. These labels denote the functions actually tested, not the full architectures.

![Figure 14](figures/figure-252-FR.png)

*Figure 14 — Influence of interdependence intensity on the fraction of optimal value. Means from the two series combined: twelve worlds per intensity and twenty contexts per world. The exhaustive optimum is reserved for evaluation.*

English figure key: Y: value / optimum (%). X: weak, strong, very strong interdependencies. P4 fidèle = faithful P4.

*Table 31 — Fraction of optimal value, two combined series.*

| Architecture | Weak | Strong | Very strong |
| --- | --- | --- | --- |
| P0 | 91.02 % | 46.23 % | 32.03 % |
| P1 | 92.96 % | 72.79 % | 66.28 % |
| P3C | 95.57 % | 84.36 % | 82.70 % |
| P4 100000 | 99.11 % | 94.74 % | 93.27 % |
| Strengthened P4 | 98.65 % | 98.01 % | 97.44 % |
| P5 | 98.78 % | 98.25 % | 97.71 % |
| Faithful P4 | 100.00 % | 100.00 % | 100.00 % |

*P4 100000 = biased model after 100,000 virtual observations; strengthened P4 here refers to the biased model recalibrated by synthetic field observations.*

When interactions are strong, P0 reaches 46.23%, P1 72.79%, P3C 84.36% and faithful P4 100% of optimal value. For very strong interactions, P0 falls to 32.03%. The faithful architecture produces mean value relative to the optimum approximately 18.5% higher than P3C in the strong regime and 20.9% in the very strong regime (ratio of mean ratios). These differences illustrate a conditional hypothesis: representing and exploiting interdependencies can be decisive. They do not measure actual human team performance.

*Table 32 — Exact optimal-solution frequency, strong regime.*

| P0 | P1 | P3C | Biased P4 | Recalibrated P4 | P5 | Faithful P4 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.00 % | 2.08 % | 7.50 % | 35.83 % | 53.33 % | 59.58 % | 100.00 % |

Moving from the biased to the recalibrated model increases the mean fraction of the optimum from 94.74% to 98.01%. The additional expert signal raises this value to 98.25%. The faithful model provides a potential reference (100% value and exact solutions on the 240 strong-interaction cases), not a better-informed competitor P5 is expected to beat. Intensive training does not by itself correct systematic simulation bias.

### 8.3. Acquired mastery and strategy reuse

On six worlds with strong interdependencies, a model is learned from 100,000 virtual observations. A library then stores distinct strategies obtained after 10, 100 and 1,000 planning games. It selects a strategy based on its model and retains the sectoral proposal. Tests use 200 unseen contexts and 200 out-of-distribution contexts per world, totaling 1,200 of each type. The 59,049 portfolios constitute the exhaustive reference, not a number of training episodes.

*Table 33 — Mastery and reuse in the faithful model.*

| Virtual games | Memorized strategies | Value / optimum, unseen | Exact, unseen | Exact, out of distribution |
| --- | --- | --- | --- | --- |
| 10 | 2.8 | 99.747 % | 85.42 % | 45.75 % |
| 100 | 7.0 | 99.972 % | 95.50 % | 66.33 % |
| 1000 | 13.0 | 99.998 % | 98.08 % | 76.92 % |

After one thousand games, reuse examines on average thirteen memorized strategies and one sectoral proposal, versus 59,049 combinations in the exhaustive reference: about 4,218 times fewer candidates to examine. Quality is 99.998% of optimal value on new contexts and 99.65% out of distribution; exact frequency nevertheless falls from 98.08% to 76.92%. This candidate reduction is not equivalent to a measurement of computing time saved relative to the best classical algorithm; context checking remains necessary.

### 8.4. Annual dynamic replay over twenty years

*Table 34 — Cumulative intervention value before architecture costs, myopic annual decisions.*

| Architecture | Weak | Strong | Very strong |
| --- | --- | --- | --- |
| P0 | 154.64 | 153.99 | 153.47 |
| P1 | 159.26 | 235.78 | 309.27 |
| P3C | 161.13 | 264.75 | 359.73 |
| P4 100000 | 167.95 | 297.84 | 413.16 |
| Strengthened P4 | 166.64 | 307.15 | 428.17 |
| P5 | 166.55 | 308.30 | 430.70 |
| Faithful P4 | 168.83 | 311.97 | 437.30 |

Decisions modify a sectoral capital stock. The policy remains myopic: it chooses at each date one time step ahead and does not solve the twenty-year trajectory. Immediate investment costs are partly included; architecture-specific costs are not. In the strong regime, P5 produces 308.30 units versus 153.99 for P0, 235.78 for P1 and 264.75 for P3C; its maximum additional cost compatible with a net advantage at unchanged gross value is therefore respectively 154.31, 72.52 and 43.55 units. This motivates a trajectory game rather than a simple annual replay.

## 9. Learning to optimize development trajectories

### 9.1. Two planning environments

Learning territorial governance must incorporate the long-term consequences of decisions. Two discrete games are constructed: a first with three sectors, 125 states, seven actions and nine coefficients; a second with five sectors, 243 states, sixteen actions and forty coefficients. Each game uses 120 worlds for each of three interdependence regimes and a twenty-year horizon. The sixteen actions of the second game theoretically yield 16²⁰ sequences, but dynamic programming exploits state structure and permits an exact optimum. The future scenario and stock dynamics are known to the planners; this favorable assumption is unrealistic for a territory.

In the first game, the equal-horizon control reveals that most of the gain is accessible through classical planning. With very strong interdependencies, mean twenty-year value fractions reach 96.49% for P0, 99.90% for P3C and 99.84% for P4. At two years, these values are only 32.72%, 33.03% and 32.78%. The benefit of a long horizon must not be wrongly attributed to intensive learning. The second game introduces positive and negative interactions as well as competing investments.

### 9.2. Equal-horizon comparison and the additive principle

The second game uses 3,000 virtual observations, 60 synthetic field observations, 12 additional expert information items for the enriched model and 100 independent validation observations. P4R and P5 share the same information and initial model. Systematic P5 adopts the enriched model; cautious P5 retains P4R's plan and adopts the alternative only if the estimated lower bound of the gain is positive. The true evaluator does not participate in this selection. Investment costs are already deducted from value, but specific expertise and validation costs remain to be estimated.

*Table 35 — Mean fraction of optimal value, identical twenty-year horizon.*

| Architecture | Weak | Strong | Very strong |
| --- | --- | --- | --- |
| P0 | 98.73 % | 82.52 % | 62.23 % |
| P3C | 97.74 % | 96.49 % | 95.24 % |
| Strengthened P4 | 96.54 % | 97.60 % | 98.71 % |
| Systematic P5 | 98.09 % | 98.96 % | 99.36 % |
| Cautious P5 | 97.08 % | 98.17 % | 99.00 % |

![Figure 15](figures/figure-273-FR.png)

*Figure 15 — Cumulative investment and intervention trajectories, five-sector model with very strong interdependencies. One hundred and twenty worlds. Investment costs deducted, architecture costs not deducted.*

English figure key: Y: cumulative value (units). X: year. Legend: P0; P3C; strengthened P4; cautious P5; theoretical optimum.

In the very strong regime, P0, which knows the direct parameters exactly but ignores interactions, reaches 62.23% of optimal value. P4R reaches 98.71% and cautious P5 99.00%. Cautious P5 finds the exact best value in 17.5% of worlds, versus 14.17% for P4R. The two measures must therefore be distinguished. Cautious P5's mean cumulative value is 295.00 units versus 192.66 for P0 (+53.1%), 285.11 for P3C and 294.32 for P4R. Ratios of mean values differ from means of world-level ratios.

The inclusion-principle control is instructive: across the 360 configurations of the three regimes, systematic P5 performs worse than P4R in 20.56% of cases. Cautious P5 regresses in only one case out of 360 (0.28%, a loss of 0.053 unit). This is not a guarantee of non-regression and full validation cost is not included. With weak interdependence, P0 may outperform enriched variants: accuracy of the sectoral model and weak interactions limit the marginal value of a more complex system.

### 9.3. Library of territorial policies and meta-selection of learning

A reuse test retains optimal policies calculated in a faithful model. Six worlds, fifty virtual training contexts and fifteen test contexts per world in two regimes (180 independent problems) compare 1, 10 and 50 memorized policies. In comparable contexts, trajectory quality rises from 85.36% to 90.79% and then 92.42%. In modified contexts, it rises from 80.14% to 86.30% and then 88.48%. Fifty policies require about 1,000 successive decisions versus 77,760 state-action evaluations in full dynamic programming. Computing gain is not measured at equal quality. Test size was reduced after exceeding computing resources; a generalizable policy remains to be learned.

A complementary benchmark concerns learning selection: 120 predefined families at five complexity levels, twelve demands per year, three annual acquisition attempts and common capped reinvestment. Thirty candidate policies are compared on 300 training worlds, 300 validation worlds and then 600 test worlds. Success is probabilistic and problem-solving value is set at 60% without mastery and 100% with mastery. These two percentages are assumptions of this benchmark alone, not results from the trajectory game.

*Table 36 — Meta-selection of acquisitions: comparison on 600 independent worlds.*

| Indicator | P4R | Candidate P5 | Cautious P5 |
| --- | --- | --- | --- |
| Capability stock | 6.75 | 7.65 | 6.75 |
| Reuses | 26.72 | 29.27 | 26.72 |
| Mean maximum depth | 0.39 | 0.67 | 0.39 |
| Gross value | 526.18 | 529.90 | 526.18 |
| Acquisition costs | 22.17 | 25.45 | 22.17 |
| Problem-solving costs | 65.59 | 64.97 | 65.59 |
| Pilot costs | 0.00 | 0.30 | 0.00 |
| Net value | 438.42 | 439.17 | 438.42 |

The candidate acquires 13.3% more capabilities but adds only 0.17% net value. The mean validation difference is +0.095 unit; its approximate one-sided 95% lower bound is −0.644. The cautious rule therefore retains P4R's policy. Overall meta-training and development costs are not included. The two games remain independent at this stage; a problem-solving saving does not mechanically produce a better trajectory without modeling acquisitions and their effects on accessible choices.

### 9.4. Coupling the two games: shifting the frontier of possibilities

The coupled model comprises three sectors and four capabilities (water, energy, logistics and water–energy optimization, the latter requiring both sectoral capabilities). The three sectoral stocks take three levels; the four capabilities are binary, yielding 432 nominal states. Nine actions are possible, some prohibited depending on state. An acquisition takes a year, entails a cost and may fail; it subsequently increases production, reduces operating costs or unlocks joint investment. Stochastic dynamic programming computes the policy maximizing expected value. The references called oracles know the parameters and future demand, but not future random realizations. Published values are mean realizations of these policies.

The protocol comprises 160 training worlds, 200 validation worlds, 600 independent test worlds and eight policies, yielding 96,000 annual records. P4R and P5 have the same acquisition possibilities and planner; P5 has an external estimate and an independent pilot indicator. The consultation rule is selected on training and then subjected to an approximate one-sided lower bound on validation. If it is negative, cautious P5 retains P4R. The model simulates neither capability obsolescence nor unconstrained creation of new technologies; future demand is known to all planners.

![Figure 16](figures/figure-285-FR.png)

*Figure 16 — Shift in the frontier of possibilities through capability acquisition. Cumulative means over 600 worlds. Optima are values realized by policies maximizing expected value, with fixed or evolving capabilities.*

English figure key: Y: cumulative net value (units). X: year. Legend: fixed-capability optimum; evolving-capability optimum; strengthened P4; adaptive P5 candidate.

The fixed-capability optimum reaches 82.31 units versus 93.63 with evolving capabilities (+13.76%). Learning investments create a relative loss in the initial years (−9.85 units after ten years), which disappears around year fifteen and becomes an advantage of 11.32 after twenty years. The shift in the optimum does not arise from comparing algorithms playing the same game: extension of accessible actions following capability acquisition changes the model's optimum.

*Table 37 — Economic assessment of the coupled model, twenty years.*

| Architecture | Gross value | Accounted costs | Net value |
| --- | --- | --- | --- |
| Fixed P0 | 112.34 | 30.40 | 81.94 |
| Fixed P4R | 112.62 | 30.32 | 82.31 |
| Evolving P4R | 131.35 | 40.96 | 90.38 |
| Systematic P5 | 132.03 | 42.57 | 89.47 |
| Adaptive P5 candidate | 132.77 | 41.83 | 90.94 |
| Cautious P5 | 131.35 | 40.96 | 90.38 |
| Evolving optimum | 135.40 | 41.76 | 93.63 |

*Costs include investment, acquisition, operation and simulated expertise, but not the full fixed costs of AI or meta-training.*

*Table 38 — Acquisition costs and operating savings, coupled model.*

| Indicator | Fixed P4R | Evolving P4R | Adaptive P5 |
| --- | --- | --- | --- |
| Acquisition cost | 0.00 | 14.34 | 14.44 |
| Operating costs | 16.00 | 12.61 | 12.52 |
| Operating savings | 0.00 | 3.39 | 3.48 |
| Expertise | 0.00 | 0.00 | 0.84 |
| Capability stock after twenty years | 0.00 | 2.00 | 2.08 |

P4R increases its net value by 9.81% through capability acquisition, without this ability being reserved for P5. The P5 candidate adds about 0.55 unit (+0.61%; approximate paired 95% CI [−0.08; +1.19]), but the validation lower bound is negative (−1.078). Cautious P5 retains P4R. Operating savings of 3.39 and 3.48 units are already included in costs: adding them to benefits would double-count. The fixed P0 in this benchmark is not a complete scenario of Martinique without MTI; it is a mathematical control for the fixed-capability frontier.

## 10. Capability recombination and marginal value of MIN

The coupled model shows that acquiring new capabilities expands the choice space, but assumes that candidate technologies are already identified. It remains to examine how new knowledge can be discovered and under what conditions distributed human intelligence retains value when AI already has a large documentary base and search engines. Two complementary experiments examine access to an external method and progressive discovery of recombinations.

### 10.1. Expertise supplying methods, not merely parameters

The preceding graph represents expertise only as a coefficient correction. To test a function closer to the White Paper's MIN, a third benchmark constructs 63 intervention strategies from seven elementary resources combinable singly, in pairs or in threes (7 + 21 + 35), plus the conventional option. Individual contributions, synergies and complexity costs determine each combination's value. All strategies may be proposed by all architectures; none is reserved for the expert. The 40 worlds address thirty previously unseen problems per year for twenty years in the three sectors.

An external library contains 80 independent problems per sector, studied before testing. For each source problem, sixteen strategies were examined with noisy measurements; the library retains the strategy judged best and its context. It is not constructed from target problem results. Source contexts follow either mechanisms close to target mechanisms or different main coefficients (composition rules and certain synergies remain common). The expert searches the three closest contexts and proposes a method not already suggested where possible. Descriptor similarity does not guarantee transferability.

The base P4 engine proposes an ordinary exploratory strategy and two strategies from virtual search over a subset of combinations. Local observations correct the model by sector and method. P4 + search proposes a fourth strategy from an additional virtual subset. P5 with MIN instead proposes an external strategy or reverts to virtual search if redundant. All retain the conventional option and three base proposals. Distinct proposals are tested with a noisy observation; the highest-estimated strategy is adopted if it exceeds the reference.

Adaptive P5 selects one of three routes: stop after three proposals, run additional virtual search or consult MIN. The decision relies on noisy marginal benefit observed on previous demands, net of costs, with an exploration term. Actual value and the optimum remain reserved for the evaluator. Each test costs 0.15 unit, base virtual evaluations 0.024, additional search 0.008 and consultation 0.08. The cost of building the external library is assumed already incurred by source actors; actual access and documentation costs could alter results.

### 10.2. Results: conditional advantage and adaptation

![Figure 17](figures/figure-300-FR.png)

*Figure 17 — Cumulative net value in the external-proposal benchmark, 600 problems per world, 40 worlds per regime. P4 + search is distinct from strengthened P4 in the integrated graph.*

English figure key: Y: cumulative net value (units). X: P4; P4 + search; systematic MIN; adaptive MIN. Legend: Similar contexts; Different contexts.

*Table 39 — Results of the independent external-method benchmark.*

| Contexts | Architecture | Gross | Cost | Net | Consultations |
| --- | --- | --- | --- | --- | --- |
| Similar | P4 | 1,221.2 | 284.4 | 936.8 | 0.0 % |
| Similar | P4 + search | 1,317.6 | 379.2 | 938.4 | 0.0 % |
| Similar | P5 with MIN | 1,486.8 | 422.4 | 1,064.4 | 100.0 % |
| Similar | Adaptive P5 | 1,442.9 | 408.9 | 1,034.0 | 70.1 % |
| Different | P4 | 1,221.2 | 284.4 | 936.8 | 0.0 % |
| Different | P4 + search | 1,317.6 | 379.2 | 938.4 | 0.0 % |
| Different | P5 with MIN | 1,278.1 | 422.4 | 855.7 | 100.0 % |
| Different | Adaptive P5 | 1,319.6 | 379.8 | 939.8 | 10.9 % |

When contextual mechanisms are similar, systematic MIN produces 126.0 more net units than P4 + search (+13.4%; 95% CI: 106.6–145.4). When mechanisms differ, it produces 82.7 fewer units (−8.8%; CI: −96.8 to −68.6). External methods are therefore a possible source of value and of error. The benefit does not arise from an exclusive right to use a method: all architectures have the same combination grammar.

Adaptive routing retains a net advantage of 95.6 units (+10.2%; CI: 75.6–115.6) when contexts are similar. When contexts differ, its mean difference is +1.5 units (CI: −3.6 to 6.5), compatible with zero. The adaptive engine consults the library on 420.6 of 600 demands (70.1%) in the first regime, versus 65.3 (10.9%) in the second. The system thus learns from its own observations to limit an unprofitable acquisition route.

This experiment comprises 320 trajectories and 6,400 annual records. It operationalizes selection of learning routes, close to the AER and CAER principles of TLA [16] and the logic of IRAT. It does not model the full diversity of human skills, network organizational costs or unconstrained creation of new techniques. The adaptive mechanism selects an information route, not public objectives. Its gains must not be added to those of the expanded graph: environments, demands and costs differ.

The return on external expertise must therefore be estimated relative to the best alternative without MIN, not an actor deprived of AI. A meta-analysis of 106 experimental studies [21] shows that human–AI combinations are not automatically superior to the better of the two; when AI alone outperforms humans alone, combination can reduce performance. Si et al. [22] observe that AI-generated research ideas are judged more novel in a blind test with natural language processing researchers, but slightly less feasible. A study of quantitative reproducibility in social science [23] shows that teams with high AI autonomy remain behind human or AI-assisted teams. These results concern specific tasks: they do not allow inference of the substitution rate for MIN missions.

### 10.3. Progressive discovery of recombinations: protocol

The third economic game comprises 18 knowledge components and 153 latent pairs, three initially identified. Each year systems discover pairs, may consult an external source, and perform at most one acquisition trial. All pairs may be discovered by all architectures, even when information is non-public (local discovery probability is then lower). Validated activities yield benefits from the following year: production value, simulated external revenue and operating savings. The model thus permits discovery of initially unidentified possibilities, but does not freely create new families beyond the pair grammar.

Parameter p modulates the probability of trial success and public discovery rate (0.12p). Three hypothetical levels are studied: 0.60, 0.85, 0.97. The fraction of pairs related to non-public knowledge is 2%, 10% or 25%. These parameters are neither actual AI problem-solving rates nor measures of optimality rates. The advanced compiler is represented by a reuse coefficient of 0.55 versus 0.20, modulated by overlap with mastered components; it reduces costs and improves validation probability. These coefficients are assumed, not learned. MIN provides a noisy rarity signal and can reveal a relevant pair with higher conditional probability if information is non-public. Its variable cost is 0.35 unit per consultation; exploratory fixed costs of 0.025 unit/year for the compiler and 0.04 for active MIN are included.

The nine regimes are evaluated on 200 training worlds, 300 validation and 600 test worlds each, with five architectures (P4R, P5 without MIN, P5 with systematic, selective or cautious MIN). There are 27,000 twenty-year trajectories and four records per trajectory (108,000 rows). Regimes share draws; intervals are approximate and uncorrected for multiple comparisons. The selective policy is an expected-value-of-information heuristic. The cautious policy activates MIN only if the lower bound of the validation difference is positive; absence of irrecoverable fixed cost on fallback is an assumption.

### 10.4. Information scarcity rather than mission volume

![Figure 18](figures/figure-312-FR.png)

*Figure 18 — Marginal net contribution of selective MIN relative to P5 without MIN, after network costs in the model. Nine scenarios, 600 test worlds each.*

English figure key: Y: P5 net difference with vs without MIN. X: hypothetical AI competence parameter. Legend: 2%, 10%, and 25% non-public knowledge.

*Table 40 — Marginal contribution of selective MIN: additional net value and 95% CI.*

| AI parameter | 2% non-public | 10% non-public | 25% non-public |
| --- | --- | --- | --- |
| 0.60 | 0.18<br>[-0.91 ; 1.28] | 1.23<br>[0.06 ; 2.39] | 3.20<br>[1.87 ; 4.53] |
| 0.85 | -0.37<br>[-1.19 ; 0.46] | 0.50<br>[-0.44 ; 1.44] | 3.14<br>[2.22 ; 4.06] |
| 0.97 | -0.17<br>[-0.77 ; 0.42] | 0.99<br>[0.26 ; 1.71] | 3.20<br>[2.40 ; 4.00] |

The benefit is compatible with zero in all three regimes with 2% non-public knowledge. At 25%, the selective advantage is positive with an interval not spanning zero. It remains close to 3.2 units as hypothetical AI competence rises from 0.60 to 0.97: here, availability of rare knowledge matters more than the competence parameter. This finding is conditional on the structure of the discovery generator and assumed probabilities; it does not establish a general law governing MIN's evolution.

At p = 0.97 and 25% non-public information, systematic MIN averages 18.26 consultations (2.35 useful contributions, variable cost 6.39), versus 5.35 for selective MIN (1.29 useful contributions, cost 1.87). The share of useful contributions increases from 12.9 to 24.0% and consultations decrease by 70.7%. Net value rises from 282.47 to 285.14. In none of the nine scenarios does systematic MIN exhibit a statistically established positive advantage. Selective MIN is activated in the cautious test when validation justifies it; a positive candidate test result does not permit retroactive alteration of the selection rule.

*Table 41 — Economic assessment of the p = 0.97 regime with 25% non-public knowledge.*

| Indicator | P4R | P5 without MIN | P5 selective MIN |
| --- | --- | --- | --- |
| Acquired capabilities | 18.05 | 18.81 | 18.81 |
| External revenue | 11.12 | 11.18 | 11.56 |
| Operating savings | 6.48 | 6.55 | 6.55 |
| Acquisition costs | 10.92 | 9.14 | 9.14 |
| Consultations (variable cost) | 0.00 | 0.00 | 1.87 |
| Gross value | 324.26 | 325.03 | 330.90 |
| Total costs | 44.44 | 43.09 | 45.76 |
| Net value | 279.83 | 281.94 | 285.14 |

*Synthetic twenty-year values. The common production baseline (10 units/year) and costs (2 units/year) are included; savings are already in total costs. No calibration in euros.*

The net advantage of P5 without MIN over P4R is 2.11 units in this regime, and that of selective MIN is 3.20, giving 5.31 units or +1.90% in total. This breakdown is valid only within this benchmark. Gains of P5 without MIN are positive in all nine scenarios, but partly reflect the assumed reuse efficiency coefficient. Actual learning productivity must therefore be measured with distinct algorithms using common data (Section 11).

### 10.5. MIN as a network for access to the real world

AI can search publications and patents, compare documented experiences, propose mathematical models, write programs and explore combinations. External humans and organizations may possess unpublished results, tacit know-how, access authorizations, confidential industrial data or physical testing facilities. The network may also facilitate cooperation with laboratories and companies. An AI Native architecture does not presuppose human intervention for every task; it mobilizes it when direct access, validation or complementary experience has marginal value.

*Table 42 — Examples of micro-missions in the port sector.*

| Mission | Preferred route a priori |
| --- | --- |
| Analyze publications, compare ports and design a simulator | AI, authorized models and data |
| Explore strategies in a validated model | Simulation / optimization engine |
| Obtain non-public operational data from a port | MIN, with holders' consent |
| Understand an undocumented industrial failure | MIN + AI; validate experience report |
| Access a demonstrator or research partner | MIN; institutional partnerships |
| Exploit results and compile a reusable capability | AI and LTAA, domain validation |

A single external contribution can be more valuable than hundreds of easily automated analyses. MIN sizing must therefore be based on the marginal value of information and access, not a mission-count target. Analytically, if N denotes annual missions, pₐ the fraction solved directly by AI, q the probability of a useful network contribution on residual missions, G their mean incremental value, c the variable mission cost and F the annual fixed cost, then:

V(MIN) = N(1 − pₐ)(qG − c) − F.

With N = 1,000, pₐ = 97%, q = 30%, G = €20,000, c = €500 and F = €50,000 (illustrative assumptions, not simulated results), thirty residual missions and nine expected useful contributions represent €180,000 in gross value, €65,000 in expenditure and €115,000 in annual net value. The distribution of G, lead times, ability to detect AI failures and irrecoverable costs must be estimated. Parameter pₐ in this formula is not parameter p in the recombination simulator.

## 11. Meta-learning: measuring the productivity of intelligence production

Previous experiments show that system gains can arise from a larger research budget or an assumed reuse coefficient. To establish an actual productivity improvement, methods must be learned from common experiences and then compared on independent problems at equal observation budgets. No MIN is involved in the following two benchmarks. The objective is to separate problem mastery from the cost of acquiring that mastery.

### 11.1. Learning structures rather than isolated parameters

The statistical transfer benchmark defines eight binary decisions xᵢ ∈ {−1, +1}, 28 bilateral interactions and 256 actions. For each task the value function is f(x) = φ(x)ᵀθ, where φ contains the eight decisions and 28 products xᵢxⱼ (36 coefficients). Observations are perturbed by Gaussian noise of standard deviation 0.5. Four problem families are defined. In the related regime, θ varies around the family mean along six common latent directions plus residual noise; in the structural-change regime directions are replaced; in the unstructured regime coefficients vary independently around the mean. Actual latent subspaces are not supplied to the algorithms.

The five methods have 320 source problems, 128 observations per problem, i.e., 40,960 common observations. Source-task coefficients are estimated by ridge regression; their family means and covariances are learned. P4R uses isotropic or diagonal covariance, P5 regularized full covariance or an equal-weight mixture of the full covariance and its diagonal. The new problem's family is known. All methods use a linear Bayesian update; they differ in the transferred statistical assets and, for one variant, observation selection mode.

For a new trial with descriptor φ, let m be the current coefficient mean, C their covariance, y the noisy observed value, σ² = 0.25. The update is:

g = Cφ / (σ² + φᵀCφ) ;    m′ = m + g(y − φᵀm) ;    C′ = C − gφᵀC.

Active selection maximizes predictive variance φᵀCφ among 24 randomly drawn candidates not yet observed. One variant uses random selection. The recommended solution maximizes predicted value across 256 actions; the true optimum and worst value are calculated independently solely to evaluate Q and regret. The diagonal P4R and mixed-covariance active-selection P5 representatives are selected by mean regret on 240 validation problems (80 per regime, five budgets). The independent test includes 160 problems per regime, totaling 480, five methods and five measurement points, yielding 12,000 rows. The same source observation and noise draws are common to methods. Differences in operation count and computing time are not equalized.

### 11.2. Quality at equal budget and observation savings

![Figure 19](figures/figure-335-FR.png)

*Figure 19 — Mean normalized solution quality in related problems. Selected methods were chosen on validation; 160 test problems in this regime. The dashed line marks 99% normalized quality.*

English figure key: Y: normalized quality (%). X: new observations. Legend: Strengthened P4; P5 without MIN.

*Table 43 — Structure transfer: mean quality and exact frequency in the related regime.*

| Observations | P4R quality | P5 quality | P4R exact | P5 exact |
| --- | --- | --- | --- | --- |
| 4 | 74.89 % | 90.01 % | 5.62 % | 20.00 % |
| 8 | 80.85 % | 96.89 % | 8.75 % | 51.25 % |
| 16 | 89.45 % | 99.07 % | 20.62 % | 71.25 % |
| 32 | 98.12 % | 99.56 % | 61.88 % | 81.25 % |
| 64 | 99.81 % | 99.84 % | 86.25 % | 88.75 % |

P5 exceeds 99% mean quality after sixteen observations, whereas P4R crosses this threshold only at the 64-observation measurement point. Savings at the measured budgets are thus 48 observations, or 75%. This is not an individual stopping threshold, and the actual minimum budgets between measurement points are not established. At sixteen observations, P5 reaches 71.25% exactly optimal solutions versus 20.63% for P4R. The best value is found much more often without exact frequency reaching 99%. At 64 observations, both methods converge in quality.

The paired regret gain (P4R minus P5) after sixteen observations is 3.199 units (95% CI: 2.611–3.788) in the related regime. Shared structures facilitate learning new problems: full or mixed covariance makes it possible to infer several parameters jointly from one observation. This is learned transfer, not a success rate assigned to P5 in advance.

*Table 44 — Robustness to structural change: mean quality after sixteen observations.*

| Regime | P4R | P5 | Difference in points |
| --- | --- | --- | --- |
| Common structures | 89.45 % | 99.07 % | 9.62 |
| Structural change | 85.86 % | 85.77 % | -0.09 |
| Weak common structure | 88.51 % | 87.13 % | -1.38 |

In the structural-change and weak-common-structure regimes, intervals for regret differences span zero after sixteen observations. Transfer may be neutral or negative. Knowledge of common structures is therefore a capability whose domain of validity must be compiled. No adaptive fallback mechanism is implemented in this first benchmark.

### 11.3. Continuous meta-learning over twenty years

The next question is whether the system progressively improves its transfer method or merely exploits better initial assets. The second benchmark retains the eight-decision, 36-coefficient game. Common initialization relies on 320 calibration problems each with 128 observations, followed by four common annual calibration tasks (one per family, 128 observations each). These calibrations are exogenous; operational test tasks do not feed memory. Twelve new problems are addressed per world per year. Three regimes (stable, structural change in year 11, unstructured) comprise 24 worlds each, totaling 72 trajectories, 17,280 problems and 276,480 records for four methods and four budgets of 4, 8, 16, 32 observations. Budgets are checkpoints of the same sequence, not independent repetitions. Paired t intervals by period are calculated from the 24 world means, conditional on common initialization.

*Table 45 — Continuous meta-learning methods (without MIN).*

| Variant | Method updating |
| --- | --- |
| P4R | Means and marginal variances updated from all calibrations. |
| P5-A | Means updated; initial full covariance retained. |
| P5-B | Means and full covariance updated over entire history. |
| P5-C | Mixture of three models: diagonal, historical full covariance and recent covariance (20 calibrations per family), weighted by predictive likelihood. |

The pools of 24 actions and noise innovations are common. Each method selects observations from its predictive variance; P5-C weights models by the likelihood of target-problem observations. Structural change replaces latent subspaces without communicating the new subspaces to learners. Exact optimum computation is reserved for evaluation. This mixture mechanism is adaptive but does not guarantee non-regression of P5-C relative to P4R.

### 11.4. Stability, structural change and resilience

![Figure 20](figures/figure-347-FR.png)

*Figure 20 — Mean quality at sixteen observations, by five-year period. In the stable regime, P5-A and P5-B almost coincide; after structural change, P5-B and P5-C progressively relearn useful structures. Twenty-four worlds per regime.*

English figure key: Panels: stable context; structural change in year 11. Y: normalized quality (%). X: years. P4 renforcé = strengthened P4.

*Table 46 — Stable regime: mean quality at sixteen observations.*

| Years | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 88.20 % | 99.58 % | 99.60 % | 99.62 % |
| 6–10 | 88.44 % | 99.57 % | 99.60 % | 99.58 % |
| 11–15 | 87.96 % | 99.56 % | 99.58 % | 99.57 % |
| 16–20 | 88.81 % | 99.63 % | 99.61 % | 99.61 % |

*Table 47 — Structural change in year eleven: mean quality at sixteen observations.*

| Years | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 88.67 % | 99.61 % | 99.62 % | 99.56 % |
| 6–10 | 88.26 % | 99.61 % | 99.62 % | 99.57 % |
| 11–15 | 86.60 % | 85.30 % | 90.00 % | 87.68 % |
| 16–20 | 86.74 % | 86.02 % | 95.36 % | 93.41 % |

*Table 48 — Weak common structure: mean quality at sixteen observations.*

| Years | P4R | P5-A | P5-B | P5-C |
| --- | --- | --- | --- | --- |
| 1–5 | 87.37 % | 87.16 % | 86.64 % | 88.08 % |
| 6–10 | 88.17 % | 87.61 % | 86.39 % | 87.31 % |
| 11–15 | 88.14 % | 87.51 % | 85.94 % | 86.71 % |
| 16–20 | 88.20 % | 87.06 % | 86.26 % | 86.38 % |

In the stable regime, P5-A already possesses most of the relevant statistical structure. P5-B maintains approximately 99.6% quality but does not significantly improve on the initial method. Continuous productivity growth is not demonstrated when structures are stable and already mastered. The result differs after structural change: P5-A falls to 85.30% in years 11–15 and then 86.02% in years 16–20. P5-B reaches 90.00% then 95.36%. Its advantage over P4R at the end of the period is 8.63 points (difference calculated before rounding; 95% t CI: 7.86–9.40), and that of P5-C is 6.67 points (5.90–7.44). Continuous meta-learning thus improves the ability to reconstruct a useful method after structural change in this benchmark.

Without strong common structure, learning irrelevant covariances yields no systematic advantage. P5-B and P5-C even exhibit lower mean performance than P4R at the end of the period. Adaptive mixture does not suffice to eliminate all transfer errors. The architecture must combine context monitoring, retention of a reference method, independent validation and explicit stopping cost.

### 11.5. Observed productivity and potential savings

*Table 49 — Mean quality and number of problems attaining Q ≥ 99%, stable regime.*

| Observations | P4R quality | P5-B quality | P4R: Q ≥ 99 | P5-B: Q ≥ 99 |
| --- | --- | --- | --- | --- |
| 4 | 75.49 % | 90.80 % | 342 | 2,158 |
| 8 | 81.08 % | 99.36 % | 573 | 4,788 |
| 16 | 88.35 % | 99.60 % | 1,248 | 5,060 |
| 32 | 97.94 % | 99.76 % | 3,780 | 5,276 |

*5,760 problems per architecture in the stable regime. Q is normalized quality, not an exact optimal-solution frequency.*

P5-B obtains better quality with eight observations (99.36%) than P4R with 32 (97.94%): the compared observation budget is reduced by 75%, with higher quality. P4R does not reach the 99% threshold at tested budgets (maximum 32); its minimum budget for that threshold remains unknown. At sixteen observations per problem, 5,060 of 5,760 problems cross Q ≥ 99% with P5-B, versus 1,248 with P4R. The ratio 5,060/1,248 = 4.05 measures the number of problems meeting the threshold at equal observation budgets; it does not mean that the stock of real operational capabilities is multiplied by four. Common calibration costs (40,960 initial observations and 512 per world per year) and specific computing, compilation and validation costs must be included in assessing full economic productivity.

The benefit can take two forms. At constant target quality, reducing observations frees resources. At constant budget, improving decision quality can create value. The same released cost cannot be simultaneously counted as a financial saving and as a means of financing other acquisitions without deducting reinvestment expenditure. A gross saving of 48 observations per transferable problem, from the first benchmark, can be written as 48Nc, where N is the number of new transferable problems and c the unit cost. For 1,000 problems, of which 60% are transferable, at €100 per observation and €200,000 cumulative additional meta-learning and maintenance costs, conditional savings are €2.68 million over twenty years. These euro amounts are an independent illustration, not an empirical result or cost estimate.

As a projection, if an annual budget permits 640 observations and the study cost of a game is 64 observations without transfer and 16 with transfer, the number of games that can be studied per year is 640/(64 − 48f), where f is the transferable fraction. For f = 60%, theoretical study capacity rises from 10 to 18.18 games per year (363.6 versus 200 over twenty years). For f = 100%, it reaches 40 games per year. This projection assumes independent tasks, comparable quality, divisible budgets and absence of other constraints. Games studied are not necessarily validated capabilities. The continuous benchmark does not yet include automatic reinvestment: the calculation is not a dynamic simulation result.

### 11.6. Reinvesting learning savings: a twenty-year economic replay

The next step is to test the causal chain linking problem-solving quality, learning productivity, reuse of released resources, capability assets and net value. Benchmark S10 extends continuous benchmark S9 by reusing its actually calculated individual performances. It applies no flat 75% multiplier to them. Two replays are distinguished: S10a isolates the meta-learning and reinvestment mechanism; S10b reintroduces the seven architectures and more demanding conventional and individual comparators. These replays use the same 72 worlds under different policies; they are not an independent replication of S9.

*Table 50 — Protocol of the two dynamic replays.*

| Parameter | S10a: isolation | S10b: expanded comparison |
| --- | --- | --- |
| Horizon and worlds | 20 years; 24 per regime | Identical |
| Regimes | Stable, structural change in year 11, weak common structure | Identical |
| Opportunities per year | 2 audit problems; 10 operational | Identical |
| Budgets per solution | 4, 8, 16, 32 observations | Identical |
| Scenarios / variants | 9 scenarios × 7 variants | 11 scenarios × 7 architectures |
| Computed trajectories | 4,536 | 5,544 |
| Annual records | 90,720 | 110,880 |

In each world, an opportunity j has potential value sⱼ (lognormal draw with logarithmic parameters 0 and 0.35) and level ℓⱼ equal to 0, 1 or 2, with respective probabilities 0.5, 0.3 and 0.2. A higher level requires two active capabilities from the preceding level. Level represents a prerequisite class, not the mathematical dimension of the game, which remains that of S9's 256 solutions. Each year opportunities are ranked by observable potential gross value. All architectures have the same opportunities and the same obsolescence and reuse draws. Quality Q is that measured in S9 or by an additional algorithm executed on the same problems. It is normalized between the worst result and the exact optimum; it is neither an exact-solution frequency nor an empirical monetary measure.

A candidate capability enters the active stock if the operational problem solution reaches Q ≥ 99%. Immediate gross value is assumed to equal sⱼ(1 + 0.35ℓⱼh)Q/100, where h represents the importance of complementarities (1 centrally, 0.5 or 2 in sensitivity). Persistence and reuse are economic assumptions: validation on one instance does not certify generalizable mastery of a whole family of problems. Obsolescence is 6% per year (18% under stress), and structural change in year 11 removes on average half the stock. Each active capability has an annual reuse probability of 35%, a gross return of 0.15sⱼ(1 + 0.35ℓⱼh) and an additional saving of 0.10 per reuse, relative to reference problem-solving cost. One test removes all recurring returns.

### 11.6.1. Reinvestment rule and accounting

The baseline budget is 256 observations per year, including audits (64 observations, except cautious P5 in S10a: 128). Budget b ∈ {4, 8, 16, 32} is chosen before operational problems, using reserved audits: the first point whose mean quality reaches 99%, otherwise 32. The six planned research slots do not necessarily exhaust this budget. A fraction r_s of unused observation resources finances extra slots. Independently, a fraction r_g of the previous year's positive net value finances up to 128 additional observations. At most ten opportunities are addressed per year. Unused observation resources are not revenue, and reinvested observations are actually charged. Centrally, r_s = r_g = 0.5 for P4R and P5. In S10b, P0 through P4 can also reinvest at 0.25; one test gives all architectures the same rate of 0.5.

The initial operational observation price is 0.04 unit and decreases by 3% per year for all. Validation of an addressed problem costs 0.10 and maintenance of an active capability 0.045 per year. Annual fixed costs in S10b are 0.10 for P0, 0.18 for P1, 0.22 for P3C, 0.25 for P4/P4R, 0.35 for P5 without MIN and 0.38 for P5. Organized architectures incur 40,960 initial calibration observations and 512 per year at a virtual rate of 1% of the operational rate; P0/P1 do not incur that cost and benefit from exact knowledge of direct effects. S10b also increases the common observation allocation by 2.5% per year (6% under stress). This choice represents progress in computing resources, not a forecast of AI competence improvement. None of these costs is calibrated in euros.

Annual net value is defined by Vₜ = Gₜ + Eₜ − Cₜ, where Gₜ includes decision values and gross reuse returns, Eₜ is the additional reuse saving, and Cₜ comprises acquisition, validation, audits, maintenance, calibration, fixed costs and expertise. Observation savings directly reduce Cₜ when observations are not used; reinvested observations generate acquisition expenditure and are not added a second time to Eₜ. Flows are accumulated without discounting. The expected margin from one year of reuse of the final stock is calculated separately, without additional attrition; it is not a discounted asset value and is not added to the cumulative total.

### 11.6.2. Isolating the two channels: S10a

P4R uses the continually re-estimated diagonal covariances from S9; P5-A retains the initial full covariance and P5-B updates it annually. A cautious variant compares P4R and P5-B on the two reserved audits of the last three years; it uses 128 audit observations rather than 64. It activates P5-B if the mean paired gain at sixteen observations exceeds two points and at least 67% of differences are positive. The other three P5-B variants neutralize reinvestment or retain only one channel. The synthetic optimum is used to evaluate audits and validate after resolution; it is not used to select an operational solution before evaluation.

*Table 51 — Cumulative net value (S10a), central scenario, twenty years.*

| Variant | Related | Structural change | Weak structure |
| --- | --- | --- | --- |
| P4R | 28.94 | 22.27 | 23.91 |
| Initial P5-A, two channels | 160.20 | 89.74 | 19.31 |
| P5-B without reinvestment | 114.55 | 70.99 | 14.13 |
| P5-B savings only | 160.24 | 91.65 | 14.13 |
| P5-B gains only | 157.65 | 90.68 | 15.59 |
| P5-B two channels | 161.08 | 93.67 | 15.59 |
| Cautious P5, double audit | 69.65 | 5.83 | -26.30 |

![Figure 21](figures/figure-372-FR.png)

*Figure 21 — Effect of reinvesting learning resources in the related regime (S10a). Active stock and cumulative net value in synthetic units; means over 24 worlds. The stock is a set of candidate capabilities validated by the model criterion.*

English figure key: Panels: active stock (candidate capabilities); cumulative net value (synthetic units). X: territorial year. Legend: P4R; P5-B without reinvestment; P5-B savings only; P5-B both channels.

In the stable regime, P5-B rises from 114.55 units without reinvestment to 161.08 with both channels, i.e., +46.53 units (paired 95% CI: [43.23; 49.84]). Reusing released observations alone adds +45.69 units [42.28; 49.10]; reinvesting gains alone adds +43.11 [39.99; 46.22]. These contributions are not additive: policies share the same opportunities and reach the ceiling of ten problems per year. Active stock rises from 58.83 to 95.92 candidate capabilities; cumulative validations from 98.58 to 158.58. Two-channel P5-B uses on average 2,021 operational observations versus 4,503 for P4R. This mechanism can thus valorize released resources in a context where they can be reallocated.

The specific advantage of continuous covariance updating over its initial version is distinct: P5-B minus P5-A is +0.88 unit in the stable regime (CI [−2.67; 4.43]), +3.93 after structural change [1.19; 6.67], and −3.72 without strong structure [−6.36; −1.08]. Initial meta-learning often suffices to exploit stable structure; updating is especially useful for readaptation. The cautious double-audit variant loses value when the information needed to choose a method costs too much. Retaining P4R's strategy does not ensure economic non-regression when evaluation costs have already been incurred.

### 11.7. Strategic comparison with references without MTI: S10b

To avoid restricting the test to organized architectures, S9 problems were regenerated using the same seeds and noise innovations. Four new algorithms were executed. P0 knows the eight direct effects exactly and conducts local search by successively changing one decision; P1 retains this possibility and can use an individual Bayesian optimizer that learns the 28 interactions from a generic prior. This direct-knowledge privilege and absence of collective calibration cost deliberately favor references without MTI. P3C adds an engine with collective memory and passive observations; P4 adds the active observation-selection engine; P4R retains the same portfolio and benefits from a strengthened reinvestment rule in the central scenario. P5 without MIN adds the full-covariance and mixture methods from S9. P5 retains all these methods and may request complementary expert information.

Portfolios are additive. Two audit trials of 32 observations are paid for each year; the incumbent and a challenger are compared on a reserved problem (P0 uses both problems). The selection score uses audits from the last five years: 1.2 × mean quality/100 + 0.85 × frequency of crossing Q ≥ 99 − observation cost. The challenger is adopted only if it has at least two evaluations and an estimated advantage greater than 0.05. This system retains previous methods but guarantees neither optimal choice nor absence of losses. P0 through P4 can also acquire, validate, reuse and combine capabilities; the test is a favorable approximation of their innovation ability. A greater share of P4R/P5 gains is reinvested in the central scenario; the equal-reinvestment scenario controls this difference.

MIN is represented solely by access to six additional noisy coefficients (standard deviation 0.25), with availability of 10% centrally, 2% or 25% in sensitivity, and unit cost 0.35. When information is available on the reserved audit, P5 evaluates the expert variant against P5-B instead of the ordinary challenger. Operational use is reserved for situations in which P5-B is the incumbent and at least two recent audits permit estimation of marginal value greater than cost + 0.05. This information-access model reproduces neither creativity, professional relationships nor real MIN missions. Comparison with P5 without MIN includes costs and the audit modification.

*Table 52 — Twenty-year economic assessment, S10b, related structures, central scenario.*

| Architecture | Gross value | Reuse savings | Simulated costs | Net value |
| --- | --- | --- | --- | --- |
| P0 | 226.23 | 15.88 | 195.83 | 46.29 |
| P1 | 252.61 | 22.39 | 201.91 | 73.09 |
| P3C | 245.01 | 19.19 | 213.58 | 50.62 |
| P4 | 243.58 | 18.54 | 215.48 | 46.64 |
| P4R | 259.76 | 20.52 | 232.88 | 47.39 |
| P5 without MIN | 311.49 | 33.89 | 188.66 | 156.72 |
| P5 | 311.42 | 33.87 | 190.01 | 155.28 |

In this context, P5 produces a net increment of 109.00 units over P0 (+235.5%), 82.19 over P1 (+112.5%) and 107.89 over P4R (+227.7%). Percentages use the comparator's net value within the simulated scope as denominator; they do not concern the entire territorial economy. P1 outperforms certain partial architectures in this model, notably because its optimizer benefits from knowledge of direct effects without collective infrastructure cost. The option to use this method is retained in higher portfolios, but calibration and selection errors may cost more than the value produced. The result therefore does not mean that each stage of building MTI is independently profitable.

*Table 53 — Assets, quality and productivity over twenty years, S10b, related structures.*

| Architecture | Cumulative validations | Active stock | Level-2 stock | Quality¹ (%) | Direct cost² | Valid. / 100 obs. |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | 75.8 | 46.4 | 10.3 | 96.50 | 1.78 | 1.86 |
| P1 | 110.3 | 69.6 | 14.6 | 98.32 | 1.19 | 2.78 |
| P3C | 97.5 | 61.6 | 13.2 | 96.72 | 1.30 | 2.59 |
| P4 | 93.3 | 58.1 | 12.5 | 96.64 | 1.38 | 2.45 |
| P4R | 105.8 | 67.0 | 13.0 | 96.84 | 1.36 | 2.46 |
| P5 without MIN | 155.7 | 94.8 | 16.8 | 99.02 | 0.51 | 7.98 |
| P5 | 155.6 | 94.7 | 16.7 | 99.02 | 0.51 | 7.99 |

*¹ Mean weighted by number of operational problems addressed. ² Mean, across worlds, of the ratio of acquisition and validation to number of validations (excluding audit, calibration, maintenance and infrastructure costs). Productivity is the mean of world-level ratios, not the ratio of means. Prerequisite levels are hypothetical and do not measure intrinsic algorithmic difficulty.*

P5 has 94.71 active capabilities versus 69.58 for P1 and 66.96 for P4R. It addresses 189.79 operational problems versus 140.58 for P1 and 160.29 for P4R; its cumulative operational observation budget is 2,038 versus 3,965 and 4,299. Direct cost per validation is 0.51 unit versus 1.19 and 1.36. The number of active level-2 capabilities increases more modestly (16.71 versus 14.62 and 12.96). Maximum level is identical in this restricted graph: divergence in maximum masterable complexity is therefore not demonstrated. The expected margin from one year of reuse of the final stock is 5.53 units for P5, versus 4.65 for P1 and 4.19 for P4R; it is informative but not added to the balance.

![Figure 22](figures/figure-385-FR.png)

*Figure 22 — Cumulative net value over twenty years for the main architectures (S10b, central scenario, 24 worlds per regime). Research and startup costs are deducted when incurred; the curves are not GDP trajectories.*

English figure key: Panels: related structures; structural change in year 11; weak common structure. Y: cumulative net value. X: year. P5 sans MIN = P5 without MIN.

*Table 54 — Paired net differences, P5 minus comparator, S10b, central scenario.*

| Regime | Comparator | Net difference | 95% CI (24 worlds) |
| --- | --- | --- | --- |
| Related | P0 | +109.00 | [+101.41 ; +116.58] |
| Related | P1 | +82.19 | [+74.55 ; +89.84] |
| Related | P4R | +107.89 | [+99.65 ; +116.13] |
| Related | P5 without MIN | −1.44 | [−1.65 ; −1.22] |
| Structural change | P0 | +51.38 | [+45.90 ; +56.86] |
| Structural change | P1 | +21.45 | [+15.78 ; +27.13] |
| Structural change | P4R | +46.25 | [+40.35 ; +52.15] |
| Structural change | P5 without MIN | −1.29 | [−1.53 ; −1.06] |
| Weak structure | P0 | −32.12 | [−36.91 ; −27.32] |
| Weak structure | P1 | −54.48 | [−58.38 ; −50.58] |
| Weak structure | P4R | −30.20 | [−34.45 ; −25.94] |
| Weak structure | P5 without MIN | −1.50 | [−1.91 ; −1.10] |

After structural change, P5 retains an advantage over P1 (+21.45 units, CI [15.78; 27.13]). Without strong common structure, P5 produces 13.10 units versus 45.21 for P0, 67.57 for P1 and 43.29 for P4R: the enriched collective method covers its simulated costs but produces net value 80.6% below P1 and 69.8% below P4R. These negative results are retained. Paired t intervals are calculated on the 24 worlds of each regime, without multiplicity correction; they do not represent uncertainty about model structure, prices, costs or actual demand. Comparisons concern algorithmic approximations, not actual teams.

### 11.8. Sensitivity analysis, costs and residual value

*Table 55 — Breakdown of cumulative costs, S10b, related structures.*

| Item | P1 | P4R | P5 without MIN | P5 |
| --- | --- | --- | --- | --- |
| Acquisition and validation | 130.63 | 142.77 | 79.98 | 79.94 |
| Selection audits | 38.93 | 38.93 | 38.93 | 38.93 |
| Stock maintenance | 28.75 | 26.69 | 43.25 | 43.24 |
| Annual calibration | 0.00 | 3.11 | 3.11 | 3.11 |
| Initial calibration | 0.00 | 16.38 | 16.38 | 16.38 |
| Fixed costs | 3.60 | 5.00 | 7.00 | 7.60 |
| Expertise (MIN) | 0.00 | 0.00 | 0.00 | 0.80 |
| Total simulated costs | 201.91 | 232.88 | 188.66 | 190.01 |

![Figure 23](figures/figure-391-FR.png)

*Figure 23 — Sensitivity of the P5 − P1 net value difference to economic assumptions (S10b). Colors indicate sign and magnitude of the difference within the synthetic scope; eight of eleven scenarios are shown.*

English figure key: Title: P5 − P1 net difference after twenty years (synthetic units). Columns: Related; Structural change; Weak structure. Rows: Central; Equal reinvestment; No reinvestment; Low-cost observations; Costly validation; Faster computation; No recurring returns; Strong complementarities. Color scale: net difference.

At identical reinvestment, P5's advantage over P1 remains 80.93 units in the related regime. Without reinvestment it is 43.43. When observations are four times less costly, the gain falls to 20.53 in the stable context and becomes negative after structural change (−4.63). If validation and maintenance costs rise simultaneously, stable gains fall to 40.36. Without reuse returns, P5 retains a stable gain of 54.39 through decisions and lower observation expenditure. These results show that profitability depends on the value of new opportunities, problem-solving and validation costs and transferability, not solely solution quality. S10b's eleven scenarios do not constitute an exhaustive factorial design; interactions between parameters remain to be explored.

The MIN proxy produces a negative net difference of −1.44 units relative to P5 without MIN in the stable context, −1.29 after structural change and −1.50 without strong structure. The 25% availability scenario increases audit and expertise expenditure without demonstrating its profitability here. However, the model represents only six coefficient measurements, whereas the recombination benchmark of Section 10 addressed another form of information access. No general conclusion of MIN's uselessness follows. The result reinforces selective activation and a structure with limited fixed costs. In the related regime, adding the MIN proxy reduces gross value by 0.07 unit and reuse savings by 0.02, while increasing total costs by 1.34 units. Consultations cost 0.80 unit and the fixed increment 0.60; small reductions in other expenditures partially offset these items. Of 2.29 consultations on average, 2.21 serve audits and only 0.08 operation. Some consultations replace an ordinary comparative audit: the opportunity cost is not causally isolated. The economic failure thus arises from the weak informational benefit of this proxy and selection costs, not solely the consultation price.

### 11.9. Scope of the economic coupling

S10 connects, within a single replay, quality calculated in a game, observation-budget selection, capability validation, opening opportunities conditioned on prerequisites, economic returns and reinvestment. It provides a conditional demonstration of the possibility of durable economic divergence. It does not yet implement a fully endogenous loop creating new games: operational problems are generated in advance and do not retrain covariances; method updates remain fed by S9's exogenous calibration games. Increased normalized quality is translated into economic value by a hypothetical function. Validation sees the synthetic optimum after solving, and a candidate capability can be reused by assumption; independent validation of its generalization and real cost remains necessary. The model does not compute an optimal macroeconomic trajectory as benchmark S5 does, and prerequisite levels are not new games of increasing dimension.

Three elements must therefore be distinguished: (i) cognitive performance actually computed, (ii) the reallocation mechanism tested by economic simulation, and (iii) actual deployment profitability, which is not demonstrated. P5's gain over P4R in related contexts is substantial in this model, but the specific gain from continuous updating over a good initial method is small in a stable context; superiority is neither automatic nor general. The system should be able to forgo a module or method when no net benefit is expected. S10 results must not be added to other benchmark results.

### 11.9.1. Accounting attribution and conditionality of transfer

*Table 56 — Accounting breakdown of net gain, S10b, related regime.*

| Item | Contribution (units) |
| --- | --- |
| Additional gross value | +51.73 |
| Reuse savings | +13.38 |
| Acquisition and validation savings | +62.78 |
| Additional maintenance cost | −16.56 |
| Additional fixed cost | −2.00 |
| Other costs | −0.00 |
| Net difference P5 without MIN − P4R | +109.33 |

Acquisition and validation savings (62.78 units) exceed the increase in gross value (51.73). Reuse also contributes to the gain. This breakdown does not causally isolate compilation, transfer and meta-learning functions. The non-significant −0.8% difference between P5 and P4R in the expanded graph (S3) remains a distinct and valid result. S10 gains depend on the quality of learned structures and economic assumptions. Profitability of the transfer tested must not be confused with that of all MTI modules.

### 11.10. Learning to select intelligence production methods

In S10, worlds were mainly characterized by a homogeneous transferability regime. A real territory encounters related problems, new problems and structural changes simultaneously. A cumulative architecture must therefore retain previous-level methods and know when to activate additional functions. S11 addresses this question in two stages: an exploratory four-observation pilot (S11a), then a test on new seeds (S11b), which makes the same direct information available to enriched methods and the individual reference. The second test was defined after examining the pilot; its test sample is distinct. No latent type is communicated to the selector. Neither test includes MIN, and they represent only the cognitive functions of P4R and P5 under study. They are not a new comparison of all architectures P0 through P5.

### 11.10.1. Mixed problems and first selection test

The generator retains the eight binary decisions, 28 interactions and 256 strategies of S9. Four families are known; related structures rely on six latent factors. Structure parameters are estimated from 320 calibration games each comprising 128 noisy observations, totaling 40,960 observations. In each world, initial probability of a related problem is 20%, 50% or 80%. In half the worlds, 45% of related draws adopt another structure from year 11; other problems are unstructured. Types are used only after solving for evaluation. Each world contains 200 games over twenty years. The S11a protocol comprises 2,400 selector training games, 1,600 validation games and 14,400 test games distributed among 72 distinct worlds (24 per initial probability).

S11a observes four common strategies and estimates the expected gain of a transfer method from predictive likelihood. The individual method benefits, as in S10, from knowledge of the eight direct effects, whereas diagonal or full-covariance engines do not use that information to condition their priors. The selector is trained on quality gain and cost; it does not know the actual problem category. Reference P1 chooses budget on validation. P4R retains P1's method or adds the diagonal method; P5 can substitute full-covariance transfer. The central initial price is 0.04 unit, with three prices in sensitivity. Selector training costs are assumed already financed in this pilot, but collective calibration and operation remain charged.

*Table 57 — Cumulative net value over twenty years, S11a, exploratory pilot.*

| Initial related probability | P1 | P4R | Systematic P5 | Selective P5 |
| --- | --- | --- | --- | --- |
| 20% | 115.21 | 94.21 | 103.64 | 103.51 |
| 50% | 119.50 | 98.44 | 144.37 | 137.80 |
| 80% | 121.76 | 100.62 | 180.63 | 163.02 |

The simple selector dominates neither systematic transfer nor P1 in all worlds. At 20% initial probability of related context, selective P5 remains below P1 (103.51 versus 115.21). Furthermore, retaining a P1 strategy without exploiting its information in enriched strategies does not guarantee an optimal comparison. These observations motivate the second experiment, not an ex post modification of the first test's results.

### 11.10.2. Conditioning on common context and selection on validation

In S11b, the eight direct effects are observed by all methods, exactly in the central case, with normal noise of standard deviation 0.35 in sensitivity. Their cost, common to architectures, is assumed zero. P1 uses a generic prior on the 28 interactions. Enriched engines condition their estimated diagonal or full distributions on this information: given direct measurement vector z, mean m, covariance C, selection matrix H and noise covariance R, the conditional mean is m + C Hᵀ(H C Hᵀ + R)⁻¹(z − Hm); covariance is reduced by C Hᵀ(H C Hᵀ + R)⁻¹ H C. The unconditioned full method is retained as an ablation. The first four observations are common and included in budgets {4, 8, 16, 32}. Subsequent observations maximize predictive variance among twelve candidate strategies. The best predicted strategy is evaluated on the synthetic objective function; the true optimum serves only evaluation.

A gradient-boosted tree regression selector (HistGradientBoosting) learns, on 2,400 distinct problems, the expectation of a score combining quality and probability of reaching Q ≥ 99%. It uses only observable descriptors: family, direct effects, likelihoods of the four observations, likelihood ratios and posterior uncertainty. No latent type is supplied. The proxy score is 1.2Q/100 + 0.85 × 1(Q ≥ 99%) − cb, where c is observation price and b budget. P1 can select its budget from its own descriptors. P4R preserves the validated P1 policy and may activate a conditioned diagonal method; selective P5 preserves P4R's policy and may activate a conditioned full method. On 1,600 validation problems, substitution margins are chosen among 0, 0.03, 0.08, 0.15, 0.30 and infinity (deactivation). Variable selection cost is included. Methods and thresholds are then frozen, with configurations validated at different prices. Systematic P5 always uses conditioned full covariance, with a price-dependent validated budget; the unconditioned ablation ignores direct effects.

The test uses 72 new worlds independent of the pilot, totaling 14,400 new latent games evaluated under two levels of direct-effect precision. Both precision measurements reuse the same problems: 28,800 problem-context rows are thus not 28,800 independent games. The 14,400 latent games are also reused under different policies. Regressions and covariances are not updated from capabilities validated in this benchmark. This is endogenous method selection, not yet an endogenous loop retraining the selector.

### 11.10.3. Structure detection and consequences of errors

*Table 58 — Activation of the full method and selector errors, S11b.*

| Latent type | Games | Activation, exact | Negative proxy gain¹ | Activation, noisy | Negative proxy gain¹ |
| --- | --- | --- | --- | --- | --- |
| Without strong common structure | 7150 | 4.0 % | 57.8 % | 6.3 % | 61.6 % |
| Related | 6463 | 97.5 % | 9.5 % | 90.4 % | 10.8 % |
| Modified structure | 787 | 2.0 % | 56.2 % | 5.2 % | 61.0 % |

*¹ Share of full-engine activations whose realized proxy gain, before routing fees, is negative relative to the fallback strategy. Rates concern all test problems, not only exploited opportunities. Initial price is 0.04 and decreases according to the economic rule; rates aggregate the three proportions and twenty years. Latent type is used exclusively for this ex post analysis.*

![Figure 24](figures/figure-415-FR.png)

*Figure 24 — Activation rate of the full method by actual context type, known only to the synthetic evaluator. Aggregated results from 72 worlds, initial price 0.04.*

English figure key: Title: the selector recognizes related contexts. Y: transfer activation (%). X: No strong common structure; Related structure; Changed structure. Legend: Exact direct effects; Noisy direct effects (σ = 0.35).

When direct effects are exact, the full engine is activated in 97.48% of related problems, versus 4.01% of problems without strong common structure and 2.03% of problems with modified structure. With noise of 0.35, rates are respectively 90.41%, 6.29% and 5.21%. This discrimination is obtained without context labels during selector training or operation. It nevertheless benefits from the games' low-rank structure and the favorable assumption on direct information. Moreover, 9.5% of activations in related contexts have negative realized proxy gain even with exact direct effects; context classification does not guarantee profitability of an individual decision. Activation errors in unrelated contexts remain costly. Identifying transferable structures is therefore possible in this model, but generalization to real territorial problems is not established.

### 11.10.4. Economic replay in a heterogeneous world

Value and stock rules remain close to S10: ten opportunities per year, lognormal potential value (logarithmic parameters 0 and 0.35), three prerequisite levels, validation of a candidate capability if Q ≥ 99%, 6% attrition, 35% annual reuse, validation and maintenance costs. Normalized quality is translated into gross value by the same hypothetical function. Structural change modifies new problems without additional stock withdrawal. Policies have 192 baseline observations per year, increasing 2.5% annually while unit cost falls 3% annually. All may allocate 50% of previous positive net results to at most 128 additional observations. Released observation resources may automatically serve to address other opportunities. The no-reinvestment variant deactivates only funding through previous gains. No free pilot is used: 32 observations must be reserved before starting a problem, and the budget actually consumed, including the pilot, is charged. Stock, reuse returns and levels remain assumptions, not actual capability measurements.

S11b distinguishes collective calibration cost (40,960 observations at a virtual price equal to 1% of the initial operational price) from training/validation cost for each optional branch (4,000 problems × 28 additional observations, the first four being common). P1 has a generic budget-selection method assumed already funded. The fraction of additional selector cost charged to the territory is 0%, 10% or 100%, with the central 10% assumption representing assumed pooling. Collective calibration itself is always charged. Routing costs 0.02 or 0.04 unit per problem when additional stages can be activated; fixed fees remain due. At initial price 0.04, selective P5 startup cost is 25.344 units at 10% and 105.984 at 100%. Falling computing cost and pooling can therefore be decisive. Selector choice is based on a local score, not perfect trajectory optimization.

*Table 59 — Twenty-year cumulative net value in mixed worlds, S11b.*

| Initial related probability | P1 | P4R | Unconditioned P5 | Systematic P5 | Selective P5 |
| --- | --- | --- | --- | --- | --- |
| 20% | 96.32 | 98.00 | 104.31 | 133.03 | 115.04 |
| 50% | 95.01 | 100.88 | 136.74 | 163.38 | 148.31 |
| 80% | 98.24 | 92.04 | 168.12 | 188.51 | 177.91 |

Central case: exact direct effects, initial price 0.04, 10% of additional selector training cost charged, 24 worlds per proportion. Units are synthetic. At 50% initial probability of related context, selective P5 produces 148.31 units versus 95.01 for P1, i.e., +53.30 [47.33; 59.27] (paired 95% CI). Systematic P5 reaches 163.38; the selection gain over it is negative: −15.07 [−17.53; −12.61]. At 20%, selective P5 exceeds P1 by 18.72 [12.73; 24.70]; at 80%, by 79.67 [73.97; 85.38]. These differences are not directly comparable to S10: worlds are mixed, P1's method differs, budgets may depend on context and audit costs are modified.

*Table 60 — Breakdown of results and capabilities, S11b, initial related probability 50%.*

| Indicator | P1 | P4R | Systematic P5 | Selective P5 |
| --- | --- | --- | --- | --- |
| Gross value | 243.99 | 251.75 | 268.61 | 283.17 |
| Reuse savings | 19.74 | 16.01 | 21.00 | 23.85 |
| Acquisition and validation | 139.54 | 117.90 | 70.83 | 87.65 |
| Maintenance | 25.57 | 20.84 | 27.53 | 31.07 |
| Fixed fees | 3.60 | 5.00 | 7.00 | 7.00 |
| Selection | 0.00 | 2.28 | 0.00 | 7.65 |
| Startup and training | 0.00 | 20.86 | 20.86 | 25.34 |
| Total costs | 168.71 | 166.88 | 126.23 | 158.71 |
| Net value | 95.01 | 100.88 | 163.38 | 148.31 |
| Problems addressed | 161.71 | 183.75 | 192.25 | 191.21 |
| Observations | 4,441 | 3,650 | 1,778 | 2,490 |
| Mean quality (%) | 96.10 | 93.25 | 91.67 | 95.63 |
| Cumulative validations | 116.67 | 100.71 | 97.71 | 124.21 |
| Final active stock | 79.38 | 69.71 | 58.33 | 78.67 |

The systematic method minimizes observations (1,778 versus 2,490 for selective and 4,441 for P1), but its mean quality is lower (91.67% versus 95.63% for selective and 96.10% for P1), as is its final stock (58.33 versus 78.67 and 79.38). The selector addresses more problems than P1 at lower acquisition cost; it better preserves quality and capabilities than systematic transfer without maximizing net value in the central scenario. This trade-off depends on the chosen value function. A safety or minimum-quality constraint, particularly in water or energy, may exclude a policy with high average monetary value. The benchmark does not test such an operational constraint.

![Figure 25](figures/figure-425-FR.png)

*Figure 25 — A: net results as a function of initial related-context probability. B: sensitivity of selective P5 − P1 gain to the fraction of additional training cost charged. Exact direct effects, initial price 0.04. Collective calibration remains charged in all three assumptions.*

English figure key: A: mixed world, central scenario. Y: cumulative net value (units); X: initial probability of related context (%). Legend: P1; P4R; systematic P5; selective P5. B: sensitivity of selective P5 − P1 gain. Y: fraction of selector training cost charged; X: related context (initial probability); color scale: net difference (units).

### 11.10.5. Sensitivity to prices, precision and selection fees

*Table 61 — Sensitivity of net differences relative to P1, S11b.*

| Assumption | 20% syst. | 20% sel. | 50% syst. | 50% sel. | 80% syst. | 80% sel. |
| --- | --- | --- | --- | --- | --- | --- |
| Low price: 0.01 | −15.66 | −11.96 | −14.60 | −8.81 | −10.15 | −4.70 |
| Central: 0.04 | +36.71 | +18.72 | +68.37 | +53.30 | +90.28 | +79.67 |
| High price: 0.08 | +4.80 | +9.25 | +40.53 | +34.27 | +68.85 | +56.42 |
| Full training cost: 0.04 | −3.61 | −61.92 | +28.05 | −27.34 | +49.96 | −0.97 |
| Noisy direct effects: 0.04 | +34.31 | +37.08 | +70.47 | +64.92 | +93.33 | +80.48 |

Results are highly sensitive to costs. When initial price falls to 0.01, P1 dominates both enriched variants in all three mixed worlds with exact direct effects. If additional training cost is fully charged to the territory, selective P5 is below P1 at all three initial probabilities, whereas systematic P5 remains above at 50% and 80%. With noisy direct effects, the selector retains an advantage over P1 in all three central cases; at 20%, it obtains 121.54 units versus 118.78 for systematic transfer, a difference of +2.77 [−2.65; 8.18], not statistically established. Descriptor precision, collection cost, amortization of initial learning and economic valuation of the stock therefore determine the value of selection. The optimal decision is not always to add a detector: it must produce enough value to cover its own costs.

### 11.10.6. Experimental attribution and scope of the result

*Table 62 — Paired ablations, S11b, central scenario.*

| Modification | 20 % | 50 % | 80 % |
| --- | --- | --- | --- |
| Conditioning full covariance | +28.72 | +26.65 | +20.39 |
| Selection rather than systematic transfer | −17.99 | −15.07 | −10.60 |
| Removal of reuse returns | −51.93 | −70.04 | −86.42 |
| Removal of funding from previous gains | +0.42 | +0.04 | −0.01 |

Conditioning full covariance on direct effects increases net value by 26.65 units [24.17; 29.12] at 50% relative to the unconditioned full variant, with budgets chosen separately on validation. This measures the value of context in this engine, not that of a complete symbolic compiler. Removing reuse returns costs 70.04 units [66.26; 73.82] in the same scenario: this large contribution depends directly on the assumed recurring value of the stock. Removing funding of observations through previous gains has a nearly zero effect here (+0.04 unit, CI [−0.11; 0.19]), because policies already use released resources and approach the opportunity ceiling. Unlike S10a, this benchmark does not separate a channel for planned reallocation of saved observations: it is automatic. These results are not additive and demonstrate neither general superiority of selection nor actual value of a knowledge compiler.

S11a comprises 1,512 trajectories and 30,240 annual records; S11b, 9,072 trajectories and 181,440 annual records. These 211,680 records come from two sets of 72 independent worlds reused under different policies and parameters; they are not independent observations. Student's t intervals are paired by world across 24 worlds per condition, without multiplicity correction, and do not cover model specification uncertainty. Detection relies on low-rank synthetic structures, informative descriptors and observable direct effects. Actual descriptor collection cost, assessment of capability generalization and measurement of economic gains remain to be established. S11 shows the possibility of adaptive cognitive routing and the importance of preserving validated methods, but selection does not remove the need to choose the right objective, control information cost and allow withdrawal of insufficiently profitable modules.

## 12. Independent replications and organization of intelligence at comparable cognitive power

The preceding benchmarks isolate mechanisms of mastery, capability production and transfer. Two objections must be addressed explicitly: a small number of independent worlds may make estimates unstable; a conventional reference may already perform well, learn intensively and coordinate its own investments. This section distinguishes the statistical robustness of mechanisms studied in S9–S11 from a new test, S12, of the value of organizing knowledge sharing itself. It is essential for interpreting the overall assessment. Negative findings are part of the main results.

### 12.1. Replication design and statistical units

A Monte Carlo simulation draws latent worlds, i.e., parameters and histories of problems. Learning, optimization and accounting are then performed conditional on each world. Pairing architectures on the same draws reduces noise in contrasts, but does not multiply the number of independent worlds. The new series are distinct from the original operational worlds; cognitive initialization and some historical training and validation sets are retained. Their independence is therefore conditional on these generators and initial assets. The new calculations are neither external validation nor reproduction by an independent team.

| Benchmark | Initial sample | New test sample | Computed volume and scope |
| --- | --- | --- | --- |
| Full S9 | 24 worlds × 3 regimes | 80 × 3 = 240 twenty-year worlds | 1,843,200 method-budget evaluations; 921,600 for the 4 historical methods. |
| Targeted S9 | — | 800 × 3 = 2,400 calibration histories | 38,400 evaluations; one operational game per history, no complete trajectory. |
| S10a | 72 S9 worlds | Same 240 worlds as full S9 | 33,600 annual records, 7 variants, central scenario. |
| S10b | 72 S9 worlds | Same 240 worlds as full S9 | 67,200 annual records, 7 architectures and 2 scenarios. |
| Full S11b | 24 × 3 proportions = 72 | 80 × 3 = 240 new worlds | 67,200 annual records; 2 precision levels on the same games; central. |
| Targeted S11b | — | 800 × 3 = 2,400 games | 4,800 game-precision conditions; no economic replay. |
| S12 | — | 800 × 5 = 4,000 worlds; distinct training 400, validation 400 | 20,000 test trajectories, 400,000 annual rows; 40 million actor-years in central test. |

*Table 63 — Actual volumes completed for replication and the organizational benchmark. Sensitivity cases and variants share the same worlds.*

The plan targeted 800 complete worlds per regime for the historical benchmarks. This target was not reached within available computing resources: S9, S10 and S11b are repeated on 80 complete worlds per regime, with two targeted cognitive checks on 800 histories or games. The S11a pilot and other historical sensitivity cases are not fully replicated. S12, by contrast, reaches the target of 4,000 new worlds. An additional stable batch of 20 S9 worlds, not included in the balanced panel, is retained in the technical data. Commands for extension to 800 complete worlds are documented but are not counted as executed.

Paired confidence intervals estimate sampling uncertainty conditional on the model. At constant variance, going from 24 to 80 worlds multiplies the standard error by √(24/80) ≈ 0.55; this approximation does not guarantee identical precision from one new draw to another. Results are presented with actual sample sizes. The targeted checks at 800 do not replace complete trajectories, and the full set of results is not corrected for exploratory multiplicity.

### 12.2. S9 replication: meta-learning productivity and resilience

The historical solver is reused without mathematical modification: eight binary decisions, 256 configurations, 36 coefficients, active sampling, diagonal or full covariance, and four checkpoints of 4, 8, 16 and 32 observations. Each world represents twenty years with twelve operational games per year and annual calibration. Pretraining is fixed; new seeds are generated by SeedSequence([20261130, 9, regime, batch]). Four additional references permit the S10b replay. The results tensor is stored in single precision to limit its size, while aggregations and intervals are computed in double precision.

| Budget | Initial P4R | Initial P5-B | 80-world P4R | 80-world P5-B | 800 targeted P4R | 800 targeted P5-B |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 75.49 | 90.80 | 75.81 | 90.99 | 76.40 | 91.04 |
| 8 | 81.08 | 99.36 | 81.43 | 99.33 | 82.41 | 99.29 |
| 16 | 88.35 | 99.60 | 88.54 | 99.58 | 89.23 | 99.50 |
| 32 | 97.94 | 99.76 | 97.87 | 99.75 | 97.78 | 99.71 |

*Table 64 — Normalized quality Q (%) in the stable regime. Targeted tests draw one game per history and do not constitute full trajectories.*

In full trajectories, P5-B with eight observations achieves 99.33% mean quality, compared with 97.87% for P4R with thirty-two observations. The initial result (99.36% versus 97.94%) is therefore recovered. This is a 75% lower budget at the compared checkpoints, with higher mean quality, not a measure of total cost or guarantee of exact solution. Initial and annual calibration expenditures remain to be accounted for. Targeted checks on 800 histories yield 99.29% versus 97.78%.

| Years | P4R: Q (%) | P5-B: Q (%) | Difference (points) | 95% CI |
| --- | --- | --- | --- | --- |
| 1–5 | 88.53 | 99.58 | +11.05 | [10.74 ; 11.36] |
| 6–10 | 88.78 | 99.57 | +10.79 | [10.49 ; 11.09] |
| 11–15 | 86.39 | 90.10 | +3.71 | [3.25 ; 4.17] |
| 16–20 | 86.91 | 95.25 | +8.33 | [7.93 ; 8.74] |

*Table 65 — Structural change in year 11: replication on 80 worlds, 16 observations per game.*

After structural change, P5-B's end-period advantage is 8.33 points [7.93; 8.74] versus 8.63 [7.86; 9.40] in the initial sample. The targeted check on 800 histories, whose test year is drawn between 16 and 20 in the structural-change regime, yields +8.74 [7.85; 9.63]. However, replication without strong common structure still does not demonstrate a meta-learning advantage; full methods may degrade solutions. We therefore distinguish better conditional transfer productivity, resilience after structural change, and absence of evidence of continuous progression on an already mastered structure.

![Figure 26](figures/figure-447-FR.png)

*Figure 26 — S9 and S10b replications. A: mean stable quality at four budgets; original and new curves (80 worlds/regime). B: P5−P1 net differences in central replay, paired 95% replication intervals. Cognitive and economic measures are not on a common scale.*

English figure key: A: meta-learning (S9). Y: normalized quality Q (%); X: observations per game. Legend: P4R and P5-B, 24 original / 80 new worlds. B: economic replay (S10b). Y: P5 − P1 net difference (units); X: transfer, structural change, weak structure. Legend: 24 worlds/regime; 80 new/regime.

### 12.3. S10 replication: return on reinvestment

Operational results of these same 240 worlds are fed into the S10 economic simulator. Economic coefficients and selection rules are not re-estimated based on results. Differences concern new economic draws, world count, replicated scenarios and Student's t quantiles. S10a repeats the central scenario; S10b repeats the central and equal-reinvestment scenarios. This replay depends on S9: it does not constitute an additional sample of cognitive worlds.

| Regime | P1 | P4R | P5 | P5−P1<br>Central (95% CI) | P5−P1<br>Equal rate (95% CI) |
| --- | --- | --- | --- | --- | --- |
| Transferable structures | 73.69 | 47.53 | 153.39 | +79.70<br>[75.13 ; 84.27] | +78.51<br>[73.91 ; 83.11] |
| Structural change | 60.34 | 36.16 | 88.55 | +28.21<br>[25.02 ; 31.40] | +27.17<br>[24.01 ; 30.33] |
| Weak common structure | 69.68 | 41.96 | 15.66 | −54.02<br>[-55.93 ; -52.12] | −54.78<br>[-56.68 ; -52.88] |

*Table 66 — Replicated S10b: net values within simulated scope, synthetic units over twenty years, 80 worlds per regime. The equal-rate scenario sets both reinvestment rates to 0.5 for all architectures.*

The direction of all three contrasts is unchanged: in the related and structural-change regimes P5 creates more net value than P1; in the regime without strong common structure it creates less. Differences remain close to the initial values (+82.19, +21.45 and −54.48 units). When all architectures reinvest at the same rates, replicated differences are respectively +78.51, +27.17 and −54.78. The favorable result therefore does not arise exclusively from P5's higher reinvestment rate. It remains conditional on method choices, models and S10b-specific costs.

In S10a, in a stable context, P5-B replay without reinvestment gives 113.99 net units and 58.56 active candidate capabilities; with both channels, 159.92 units and 95.59 capabilities. The paired gain of +45.93 units [44.50; 47.36] confirms the initial result (+46.53 [43.23; 49.84]). Reinvesting savings alone gives 158.88; reinvesting gains alone 157.06. These effects are non-additive and capped by opportunities. The initial meta-learning variant reaches 160.34 versus 159.92 for continuous updating: superiority of continuous updating in a stable environment is not established. These figures calibrate neither the price of an actual observation nor the reuse value of a territorial capability.

### 12.4. S11b replication: structure detection and quality–cost trade-off

The second mixed benchmark is repeated on 240 new worlds with the same training and validation games, methods and selection criteria; only test games and economic draws change. Both precision levels (exact direct effects or noisy with standard deviation 0.35) are applied to the same games. Central assumptions — initial price 0.04 unit and allocation of 10% of additional training cost — are retained. Targeted checks on 800 games per initial proportion use distinct seeds and do not simulate the economic trajectory.

| Actual context | Initial exact | 80 worlds exact | 800 games exact | Initial noisy | 80 worlds noisy | 800 games noisy |
| --- | --- | --- | --- | --- | --- | --- |
| Without common structure | 4.01 | 3.78 | 2.26 | 6.29 | 6.64 | 6.19 |
| Related | 97.48 | 97.65 | 97.39 | 90.41 | 90.42 | 89.65 |
| Modified | 2.03 | 2.20 | 3.76 | 5.21 | 5.01 | 5.26 |

*Table 67 — Transfer activation frequency (%). Actual context type is used only for evaluation; aggregation by number of games.*

| Initial related probability | P1 | P4R | Selective P5 | Systematic P5 | Selective − P1<br>Adjusted CI |
| --- | --- | --- | --- | --- | --- |
| 20 % | 95.09 | 97.54 | 115.30 | 135.54 | +20.21<br>[16.58 ; 23.84] |
| 50 % | 98.49 | 99.30 | 150.34 | 165.56 | +51.85<br>[47.58 ; 56.12] |
| 80 % | 101.43 | 97.52 | 184.49 | 192.18 | +83.06<br>[78.15 ; 87.97] |

*Table 68 — Replicated S11b: cumulative net in synthetic units, exact direct effects. Bonferroni intervals for six conditions (three proportions × two precision levels).*

Recognition rates are very close to initial values. At all three central proportions, the selector retains an economic advantage over P1, but systematic transfer remains more profitable under exact direct effects. Mean quality or capability assets do not necessarily follow the same ranking. The targeted check confirms detection stability, not its actual profitability. A quality threshold, descriptor availability and collection price may reverse choices. Full pretraining cost and other observation prices are not retested here; their exploratory effects remain those of S11b, Section 11.10.

### 12.5. S12 — isolating the organization of knowledge circulation

A well-managed conventional organization can use high-level AI, carry out intensive learning, target research and reinvest its gains. Denying it these capabilities would make the strategic contrast uninformative. S12 therefore assigns no a priori success or productivity gain to P5. All forms use the same active search algorithm, direct information and investment rules; their differences lie in accessible historical knowledge channels and the costs of exploiting them. This benchmark answers a different question from S10: with an identical learning engine, does knowledge circulation justify a collective system? It does not test all cross-sector value production of MTI.

![Figure 27](figures/figure-461-EN.png)

*Figure 27 — Five organizations tested in S12. Conceptual representation of two sectors and their channels: usual contacts, strengthened network, federation, aggregated catalog and contextual index. The 100 actors and exact network are defined by the generator; this diagram is neither a map of Martinique nor the exhaustive simulated graph.*

| Code | Channel available beyond local memory | Fixed cost / actor-year | Consultation / task | Publication / observation |
| --- | --- | --- | --- | --- |
| P1 | One professional contact | 0.008 | 0.006 | 0.002 |
| P1R | Six contacts: three within and three outside the sector | 0.014 | 0.010 | 0.003 |
| P1F | Whole sector + cross-sector contacts | 0.025 | 0.014 | 0.004 |
| P4R | P1F + territorial catalog without context class | 0.040 | 0.020 | 0.006 |
| P5 | P4R + territorial family and context index | 0.050 | 0.025 | 0.007 |

*Table 69 — S12: knowledge channels and hypothetical organizational costs. Synthetic units; common local and research costs not included in these three columns.*

P1R is a deliberately demanding strengthened conventional reference: its actors can learn, reinvest and cooperate with partners from other sectors. P1F represents an intermediate space: sectoral commons without a unified territorial cognitive index. P4R and P5 in this benchmark denote memory-access variants, not the complete implementations of other benchmarks. The model allows local fallback at all levels; an installed module may nevertheless retain a fixed cost. MIN, capability graphs, production of new opportunities, joint investment strategies and actual LLM compilers are not implemented in S12.

### 12.5.1. World generator, opportunities and information

Each world comprises 100 actors grouped into ten sectors of ten, twelve problem families, two contexts and six possible actions per game. Two opportunities are drawn for each actor each year over twenty years. Family is drawn uniformly in 65% of cases; otherwise it depends on sector and opportunity rank. Global or actor-specific latent gain vectors follow a normal distribution with standard deviation 0.9; an independent perturbation with standard deviation 0.30 is added to each action. With probability p equal to 0, 0.25, 0.50, 0.75 or 1, the game uses the global vector of its family and context; otherwise it uses the local vector. Half the worlds undergo structural change in year 11, replacing latent vectors. The context descriptor is correct with probability 0.85. Observation noise is normal with standard deviation 0.40. Actors know neither actual game type nor p. The evaluator knows latent values to calculate Q.

Economic opportunities, their observable stakes and noise innovations are common to all five organizations within each world. Stakes are lognormal (logarithmic parameters −0.05 and 0.35). Targeting first prioritizes the highest observable potential value. The baseline budget is six observations per actor-year, increased identically according to annual progress of 2.5%. Additional funding uses 50% of previous-year positive gain, capped at three additional observations per actor per year. Realized budgets may differ because prior gains, early stopping and costs vary. These are common rules, not artificial equalization of total expenditures.

### 12.5.2. Memory, active search and accounting

Memory is a set of sums and observation counts indexed by actor, family, context and action. Aggregations by sector and territory are calculated from these observations, never from latent ground truth. All architectures use a common annual forgetting factor of 0.82 and a snapshot of previous memory: the diffusion delay is one year, including for local inference. P1R channels include cross-sector relationships. Reference means are regularized by an initial count of one; prior weight is capped at three. For each problem, actions are explored using an upper confidence bound (UCB, current estimate + 0.8/√(1+n)). An observation updates the estimate with weight four. At most five distinct actions or the remaining budget are explored. After at least two observations, exploration stops when the lower bound of the best choice exceeds the upper bounds of alternatives (separation coefficient 0.35). The best estimate is retained. These rules are not optimized neural policies.

Quality q is the fraction of the gap between worst and best action captured by the selected action, between 0 and 1. Gross value is observable stakes multiplied by (0.25 + 0.75q). Initial observation cost is 0.045 unit, with a common annual decline of 3%; task validation costs 0.025 and local operation 0.025 per actor-year. Fixed, query and publication costs are shown in Table 69. An active sharing policy charges publication of observations even if the local channel is ultimately chosen; consultations are charged when a nonlocal channel is used. Cumulative net is the undiscounted sum of gross value less all these costs. There is no additional reward function specific to MTI. These are not real accounting data.

### 12.6. Learning and selection of policies before testing

Three policies are proposed before the test: 0 (local memory only), 1 (adaptive sharing with margin 0.15), 2 (adaptive sharing with zero margin). The two adaptive policies compare cumulative squared prediction errors on paid observations, with a cost penalty and occasional exploration; they do not consult synthetic optima. Choice is not globally optimized by dynamic programming. The 400 training worlds are balanced over five p values (seeds 3,100,000 to 3,100,399). The two best policies per architecture are retained, then evaluated on 400 other worlds (3,200,000 to 3,200,399). The policy most profitable on average over this mixture is frozen before testing on 4,000 new worlds (3,300,000 to 3,303,999). Selection is global rather than adapted to the true p value, which the decision-maker does not know. Samples are disjoint by their seeds.

| Architecture | Local (0) | Adaptive (1) | Adaptive (2) | Selected policy |
| --- | --- | --- | --- | --- |
| P1 | 3,104.88 | 3,077.77 | 3,077.15 | 0 — local |
| P1R | 3,092.87 | 3,056.94 | 3,056.03 | 0 — local |
| P1F | 3,070.85 | 3,017.86 | 3,013.08 | 0 — local |
| P4R | 3,040.83 | 2,953.00 | 2,943.61 | 0 — local |
| P5 | 3,020.81 | 2,909.43 | 2,897.00 | 0 — local |

*Table 70 — Mean net value on 400 validation worlds, central costs. Policy chosen before access to 4,000 test worlds.*

A falsifiable hypothesis of S12 is that a more integrated knowledge circulation architecture can produce a net gain over P1R with identical algorithm and investment rule. The main contrast is the paired net difference P5−P1R for each of the five proportions. Comparison with P1F, qualities, potential repetitions and quantiles complement the analysis. Cost and broad-sharing tests were decided after the main result and are not a preregistered test. The protocol is explicit and seeds distinct, but it was not independently publicly preregistered.

### 12.7. Main result on 4,000 worlds: sharing is not profitable by construction

| p | P1 | P1R | P1F | P4R | P5 | P5−P1R |
| --- | --- | --- | --- | --- | --- | --- |
| 0 % | 3,125.09 | 3,113.08 | 3,091.08 | 3,061.07 | 3,041.06 | −72.02 |
| 25 % | 3,091.61 | 3,079.60 | 3,057.59 | 3,027.57 | 3,007.56 | −72.04 |
| 50 % | 3,083.43 | 3,071.42 | 3,049.42 | 3,019.40 | 2,999.39 | −72.03 |
| 75 % | 3,094.15 | 3,082.15 | 3,060.14 | 3,030.12 | 3,010.10 | −72.05 |
| 100 % | 3,126.13 | 3,114.12 | 3,092.12 | 3,062.10 | 3,042.08 | −72.04 |

*Table 71 — S12, main test. Cumulative net per territory in synthetic units, 800 worlds per regime; local policy retained on validation for all five organizations.*

All architectures retain the local policy in the central-cost scenario. The cognitive gain from sharing is therefore zero in this test. P5 incurs approximately 72 additional fixed-cost units relative to P1R (100 actors × 20 years × fixed-cost difference 0.036). Small trajectory differences also arise from expenditure effects on reinvested budget. P1 obtains the highest net value in all five main-test regimes. This result refutes the notion that an installed sharing system is automatically profitable. It does not refute the existence of more effective sharing policies than the three evaluated, nor the value of cross-sector integration absent from this benchmark.

### 12.8. Exploratory sensitivity: activating sharing and reducing its costs

To distinguish non-activation from the cognitive potential of channels, a fourth policy is tested after the main experiment: use the broadest accessible channel if it has a minimum observation volume, otherwise the local channel. Policies 0 and 2 are also replayed with organizational costs divided by four; other parameters are retained and decisions recalculated. The reduction concerns the three items in Table 69, not research, validation or local operating costs. It represents a frugality and automation assumption, not an observed cost. These trials use the same 4,000 worlds; they are not new independent replications.

| p | Central costs Δ | Costs × 0.25 Δ | 95% CI<br>Costs × 0.25 | Adjusted CI<br>Costs × 0.25 | Worlds P5 > P1R |
| --- | --- | --- | --- | --- | --- |
| 0 % | −227.96 | −88.26 | [-89.33 ; -87.19] | [-89.67 ; -86.85] | 0.0 % |
| 25 % | −186.07 | −47.60 | [-48.70 ; -46.50] | [-49.05 ; -46.16] | 0.2 % |
| 50 % | −151.79 | −14.55 | [-15.74 ; -13.37] | [-16.11 ; -12.99] | 18.8 % |
| 75 % | −127.75 | +8.37 | [6.99 ; 9.75] | [6.56 ; 10.18] | 67.5 % |
| 100 % | −105.92 | +29.52 | [27.94 ; 31.09] | [27.44 ; 31.59] | 90.8 % |

*Table 72 — Broad sharing, P5−P1R net differences in synthetic units. Paired t CIs and Bonferroni correction for five regimes; 800 worlds per row.*

![Figure 28](figures/figure-481-FR.png)

*Figure 28 — Effects of knowledge sharing and its costs on net value. A: P5−P1R differences in the main test and the two broad-sharing sensitivities (95% CIs). B: differences relative to P1R and P1F with broad sharing and costs divided by four (simultaneous Bonferroni-adjusted CIs for the five regimes, for each reference).*

English figure key: A: effect of organizational costs. Y: P5 − P1R net difference (units). Legend: validation-selected policy, central costs; broad sharing, central costs; broad sharing, costs × 0.25. B: demanding comparators, costs × 0.25. Y: net difference (units). X in both panels: probability of common structure (%).

At central costs, even broad sharing does not make P5 superior to P1R in any regime. When costs are divided by four, the difference becomes positive at p = 0.75 (+8.37 units) and p = 1 (+29.52). These contrasts remain positive after Bonferroni correction; however, they arise from sensitivities subsequent to the main result. At p = 0.75, P5 remains on average 1.12 units below P1F (the adjusted interval spans zero). At p = 1, P5 exceeds P1F by 7.04 units [5.95; 8.13] (adjusted CI [5.61; 8.47]). Systematic sharing is not optimized: it may perform worse than the best local or adaptive policy, particularly when p is low.

| Indicator | P1 | P1R | P1F | P4R | P5 |
| --- | --- | --- | --- | --- | --- |
| Tasks addressed | 3,972.0 | 3,972.1 | 3,972.1 | 3,972.1 | 3,972.1 |
| Normalized quality Q (%) | 89.79 | 91.68 | 92.63 | 92.59 | 93.67 |
| Experimental observations | 11,858 | 11,509 | 11,305 | 11,043 | 11,083 |
| Potential repetitions | 6,823 | 3,479 | 1,866 | 551 | 595 |
| Gross value | 3,715.16 | 3,771.73 | 3,800.10 | 3,798.78 | 3,831.42 |
| Observation cost | 405.41 | 393.54 | 386.47 | 377.14 | 378.56 |
| Validation | 99.30 | 99.30 | 99.30 | 99.30 | 99.30 |
| Local operation | 50.00 | 50.00 | 50.00 | 50.00 | 50.00 |
| Fixed organizational cost | 4.00 | 7.00 | 12.50 | 20.00 | 25.00 |
| Consultations | 2.14 | 7.36 | 12.15 | 19.00 | 23.74 |
| Publication | 5.93 | 8.63 | 11.30 | 16.56 | 19.40 |
| Total cost | 566.78 | 565.83 | 571.73 | 582.00 | 596.00 |
| Net value | 3,148.38 | 3,205.90 | 3,228.38 | 3,216.77 | 3,235.41 |

*Table 73 — Mechanisms and balance in regime p = 1, broad sharing, organizational costs × 0.25. Means over 800 worlds; economic values in synthetic units, unrounded costs used in calculations.*

### 12.9. Mechanisms, economic magnitude and distribution of results

In the p = 1 reduced-cost scenario, P5 obtains quality of 93.67% versus 91.68% for P1R and 92.63% for P1F. It uses on average 11,083 observations versus 11,509 for P1R, about 3.7% fewer. Potential repetitions decline from 3,479 to 595 (−82.9%). A potential repetition denotes an observation of the same family/context/action key already performed elsewhere but inaccessible in the selected channel. It is not necessarily waste: independent measurement is sometimes useful and situations can differ even under the same descriptor. P4R, moreover, has fewer potential repetitions than P5 in this case. The number of keys encountered is not a number of certified capabilities.

![Figure 29](figures/figure-487-FR.png)

*Figure 29 — Mean quality and potential repetitions in the broad-sharing, reduced-cost test (800 worlds per regime). Quality gains depend on the degree of common structure. Not all repetitions constitute avoidable expenditure.*

English figure key: A: solution quality. Y: normalized quality Q (%). B: potential repetitions. Y: number of observations over twenty years. X in both panels: probability of common structure (%).

The accounting breakdown clarifies why the net difference is small despite cognitive improvement: P5 produces +59.68 units of gross value relative to P1R, with −14.98 units of observation cost, +18.00 fixed cost, +16.38 consultation and +10.76 publication. Total costs rise by 30.17 units, so the net increment is +29.52. In absolute terms, P5 reaches 3,235.41 units, P1R 3,205.90 and P1F 3,228.38. Relative differences are thus 0.92% over P1R and 0.22% over P1F. These results concern the scope of S12 tasks, not the territorial economy. Gain magnitude, not just statistical significance, is decisive for an investment decision.

At p = 0.75, P5 exceeds P1R in 67.5% of worlds, but P1F in 49.5%; at p = 1, the proportions are 90.75% and 72.13%. For P5−P1R at p = 1, the 5%, 50% and 95% quantiles are −7.54, +29.23 and +65.80 units. A positive mean difference therefore does not guarantee a gain in every world. In the p = 1 sensitivity, broad-sharing P5 (3,235.41) also outperforms its adaptive policy 2 (3,196.61) and local policy (3,117.12); but at p = 0.5, P5's local policy (3,074.42) slightly exceeds broad sharing (3,071.94). Policies are limited candidates and do not demonstrate the best attainable trade-off.

![Figure 30](figures/figure-491-FR.png)

*Figure 30 — Empirical distributions of P5−P1R and P5−P1F net differences at p = 0.75 and p = 1, broad sharing and costs × 0.25. The vertical line at zero separates favorable and unfavorable worlds. The 800 worlds are paired; curves are not calibrated probabilities for Martinique.*

English figure key: Panels: probability of common structure 75% and 100%. Y: cumulative frequency. X: net difference per world (units).

### 12.10. What S12 contributes — and what it does not evaluate

S12 addresses the objection of an artificially weak conventional reference by equalizing learning engine, opportunities, baseline budget, targeting and reinvestment rule. P1R and P1F can already exploit external information and learn at their own scale. Within this scope, general economic superiority of P5 is not established. Conditional gains observed at low costs demonstrate neither that these costs will be achieved in practice nor that genuinely transferable structures are sufficiently frequent. The model represents neither full training of frontier AI, nor a coupled territorial decision game, nor optimal management of cross-sector portfolios, nor an endogenous capability recombination loop. An even better-connected conventional organization, more frugal peer-to-peer sharing or an improved federation could change the ranking.

Two forms of collective intelligence must be distinguished. Collective intelligence through sharing reduces the learning cost of problems actors already know how to address by improving circulation of their experience. Collective intelligence through integration additionally seeks to construct strategies and activities whose realization requires multiple actors, complementary resources and joint decisions. Graph, trajectory and recombination benchmarks (S3–S7) explore some of these functions, but S12 does not provide an integrated implementation of them. Comparing the results is useful for MTI design; it does not permit summing advantages or concluding unmeasured overall profitability.

P1F intermediate spaces are a deployment and research avenue. A sector, group of companies or cooperation between water and energy can share certain knowledge before building a territorial commons. Defining interfaces, access rights and validation rules should enable these assets to be connected progressively. The favorable P1F test in several configurations invites study of federated architectures rather than imposition of centralization. The real question is not the maximum network size, but the combination of its cognitive value, transaction costs and ability to facilitate collective interventions. These perspectives do not constitute an additional empirical result.

## 13. Discussion: value creation, savings and limits of attribution

### 13.1. An explicit economic assessment without adding benchmarks together

The experiments separate five contributions: improvement of decisions on existing problems; problem-solving and validation savings; coverage of more complex problems; shifting the frontier of possibilities through acquisition or recombination; and finally learning productivity and resilience. For architecture i, net value within the scope is gross value of interventions and measured external income, less investments, operation and all additional learning and AI costs. Savings included in a reduced cost are not added a second time. Non-monetary effects (continuity, service quality, resilience, preservation of living systems, equity) are retained as distinct criteria or constraints when conversion to monetary value is not justified.

For a genuine territorial assessment, with discount rate r and measured annual flows, MTI's economic advantage would be the discounted sum of net value differences between trajectories with and without MTI, accounting for startup, maintenance and obsolescence costs and residual asset value not already counted. The present simulators use synthetic units and undiscounted flows. No monetary residual value is added to them. It is impossible to directly convert these benchmark gains into GDP or euros without real data on projects and the counterfactual.

*Table 74 — Comparative assessment of main economic scopes over twenty years.*

| Benchmark / own unit | Comparison | Gross | Costs | Net or value¹ |
| --- | --- | --- | --- | --- |
| Repeated decisions, fixed space | P1 / gain over P0 | 432.1 | 84.2 | 347.9 |
| Repeated decisions, fixed space | P3C / gain over P0 | 941.1 | 167.3 | 773.8 |
| Repeated decisions, fixed space | P5 / gain over P0 | 1,000.1 | 280.9 | 719.2 |
| Accounting scenario, fixed space | P5 / gain over P0 | 1,000.1 | 220.7 | 779.4 |
| Expanded graph, interventions | P0 | 1,248.6 | 206.0 | 1,042.6 |
| Expanded graph, interventions | P1 | 1,554.8 | 221.8 | 1,333.0 |
| Expanded graph, interventions | P3C | 2,966.0 | 234.6 | 2,731.4 |
| Expanded graph, interventions | P4R | 3,781.6 | 377.1 | 3,404.4 |
| Expanded graph, interventions | P5 | 3,758.9 | 380.5 | 3,378.5 |
| Trajectories, very strong interactions | P0 at horizon 20 | — | Partial | 192.66¹ |
| Trajectories, very strong interactions | P4R | — | Partial | 294.32¹ |
| Trajectories, very strong interactions | Cautious P5 | — | Partial | 295.00¹ |
| Evolving frontier, coupling | Fixed P4R | 112.62 | 30.32 | 82.31 |
| Evolving frontier, coupling | Evolving P4R | 131.35 | 40.96 | 90.38 |
| Evolving frontier, coupling | Candidate P5 | 132.77 | 41.83 | 90.94 |
| Recombination, p = 0.97, rarity 25% | P4R | 324.26 | 44.44 | 279.83 |
| Recombination, p = 0.97, rarity 25% | P5 without MIN | 325.03 | 43.09 | 281.94 |
| Recombination, p = 0.97, rarity 25% | P5 selective MIN | 330.90 | 45.76 | 285.14 |
| S12 central, p = 1 | P1R | 3,700.55 | 586.42 | 3,114.12 |
| S12 central, p = 1 | P5 | 3,700.49 | 658.41 | 3,042.08 |
| S12 broad sharing, costs × 0.25, p = 1 | P1R | 3,771.73 | 565.83 | 3,205.90 |
| S12 broad sharing, costs × 0.25, p = 1 | P1F | 3,800.10 | 571.73 | 3,228.38 |
| S12 broad sharing, costs × 0.25, p = 1 | P5 | 3,831.42 | 596.00 | 3,235.41 |

*¹ Value with investments deducted but without specific architecture costs. Rows marked “gain over P0” omit common conventional value; others represent levels within the simulated scope. Units, models, demands and costs differ across blocks: they cannot be added. Meta-learning benchmark S9 provides quality and observation-cost indicators; replay S10 connects them to hypothetical economic accounting, presented separately in Tables 51–55. None of these blocks is a macroeconomic forecast. S11 evaluates cognitive routing and selection costs in mixed worlds (Tables 57–62), within a new non-additive scope. Section 12 presents replications and new benchmark S12, which cannot be added to other scopes.*

The first replay suggests an overall net gain of P5 of 8.49% over P0, or 9.20% in the conditional reuse scenario. In the latter, P5's net increment is 2.24 times P1's (+123.9%); this comparison of increments does not mean multiplication of territorial activity. In the expanded graph, net increment over P0 is 8.04 times P1's, but the common base differs and some conventional activities are omitted. The difference between these ratios shows why publication of absolute values, costs and denominator is essential. In the same graph, net levels for P5 (3,378.5) and P0 (1,042.6) yield a +224.0% difference, and comparison with P1 (1,333.0) gives +153.5%. Comparator P4R (3,404.4) gives −0.8%, non-significant. Replay S10, within another scope, obtains large net gains when structures are transferable and a loss when they are not. These two results must be read together without addition or extrapolating percentages to GDP. In the fixed-space model, P3C retains a net advantage over P5 (773.8 versus 719.2 units of net increment over P0): P5's additional gross value does not cover its marginal cost. Even in the accounting reuse scenario, the two architectures remain close. This counterexample is central: a richer architecture is justified only by the value of its additional functions.

![Figure 31](figures/figure-504-FR.png)

*Figure 31 — Two economic assessments with explicit costs. Left panel: accounting reuse scenario, increments relative to P0. Right panel: expanded capability graph, levels within the intervention scope. Scales are not comparable.*

English figure key: Panels: fixed space (gains over P0), replay units; expanded graph (levels), graph units. Legend: Net value; Costs.

### 13.2. What the experiments show and what they do not show

*Table 75 — Status of the hypotheses studied.*

| Assumption | Conditional result and limitation |
| --- | --- |
| Intensive learning and mastery | Trained statistical engines attain nearly 99% exact solutions in faithful sectoral models; model bias sharply reduces mastery. No universal perfection result. |
| Transfer and problem-solving savings | Strategy and structure transfer reduce regret or observation budget in related contexts; actual time and cost gains remain to be measured. |
| Interdependencies and governance | The global model's relative advantage increases in dense interactions; combinatorial size alone is insufficient. Human methods are algorithmic proxies. |
| Cognitive capital and complexity | Stocks and coverage diverge in the expanded graph, mainly through targeting and reinvestment; P4R is close to P5. |
| Frontier of possibilities | In the coupled model, capability acquisition shifts the mean optimum by 13.76%; predefined technologies and hypothetical costs. |
| MIN and complementary expertise | Advantage depends on information rarity and relevance; systematic use often unfavorable; actual profitability not estimated. |
| Meta-learning without MIN | 75% saving at compared checkpoints and more problems crossing Q ≥ 99% at equal budget; no guarantee of universal transfer. |
| Continuous meta-learning | Partial performance recovery after structural change; no demonstrated cumulative gain on a stable already learned structure. |
| Economic superiority of P5 over P4R | Not demonstrated generally. S10 shows a large net gain in transferable regimes and a loss without strong common structure; result depends on cost and value assumptions. |
| Macroeconomic effect on Martinique | Not demonstrated; models are uncalibrated and no validation on real data has been performed. |
| Reinvestment of learning savings | S10a: +46.53 units in stable regime compared with P5-B without reinvestment; conditional gain, no actual economic validation. The two channels are non-additive. |
| Selection of cognitive functions | S11: detection of related structures in mixed games from descriptors; effective conditional activation, but selection and training costs may cancel the gain. |
| Robustness of S9–S11b mechanisms | Replays on 80 new worlds per regime and targeted cognitive tests at 800 confirm the main conditional results. Common pretraining and generators; no external validation. |
| Specific organizational value (S12) | At equal engine and investment rules, local learning is selected at central costs. With broad sharing and reduced costs, limited gain in highly transferable regimes; P1F may be competitive. |

The absence of substantial advantage over P4R is not necessarily a refutation of MTI: P4R already represents an organized form of MTI. But it invalidates the notion that adding a module automatically produces net value. The theoretical non-regression result concerns the attainable maximum, not evaluation quality or decision cost. Statistical fallback reduces losses but offers no operational certainty. MIN could become a relatively lightweight auxiliary module, while compilers, AI and the LTAA produce most territorial intelligence; this is a hypothesis to test, not a conclusion of actual profitability. S10 clarifies this distinction: the economic gain from meta-learning may be substantial when released resources find profitable uses, but calibration, portfolio maintenance and audits can also destroy value. The gain of the continuous method over the initial method must be distinguished from that of transfer itself.

S11 adds another condition: transfer can be detected from contextual descriptors without knowing latent type, but the best detection policy does not necessarily maximize net value. Pretraining cost and observation price may reverse rankings. A frugal MTI architecture must have a deactivation policy and an information acquisition budget based on expected value, while respecting safety and quality constraints. Computing the attainable maximum and value realized by a costly portfolio remain distinct. S12 imposes common search methods and reinvestment rules on P1R, P1F and collective variants. Its main conclusion is unfavorable to sharing at central costs; at low costs and high transferability, net gains remain modest. Organizational value therefore cannot be assumed. The choice of a federated or integrated form must itself undergo a return test.

*Table 76 — Four scientific questions and levels of evidence.*

| Question | Answer at this stage |
| --- | --- |
| Does a collective architecture increase value relative to a territory without MTI? | Yes in several benchmarks and, for S10b, in related or structural-change regimes; no in the regime without strong common structure. P0/P1 are algorithmic proxies, not human measurements. S11 confirms gains in mixed worlds under some cost assumptions. |
| Does P5 learn more efficiently than P4R? | Yes for some transferable contexts: lower observation budget and more high-quality solutions; continuous updating helps mainly after structural change. |
| Does this cognitive advantage become a cumulative economic advantage? | S10 reveals conditional profitability of reinvestment under explicit assumptions; neither macroeconomic gain nor real MTI cost is demonstrated. S11 confirms sensitivity to training costs and observation price; no general dominance. |
| Does integrated territorial sharing outperform a strengthened conventional or federated organization? | No in the main S12 test. Yes, for some regimes and reduced costs in exploratory sensitivity, but differences are small; the test isolates knowledge circulation, not all of MTI. |

### 13.3. Limits of validity and conditions of falsification

Internal validity is limited by finite choice spaces, statistical structures favorable to transfer in certain regimes, simplified proxies for human behavior and sometimes different research budgets. So-called faithful games are correctly specified by construction. Exact algorithms can exploit decompositions and make intensive learning unnecessary. Future scenarios are known in some benchmarks, unlike real conditions. Saturation, horizon and misspecification effects have been observed. Meta-learning methods use known families and implement neither AlphaZero-type neural self-play nor unconstrained generation of scientific laws. Operational validations are model or performance criteria, not professional certifications. Replay S10 does not produce its own new games: candidate capability reusability, linear valuation of Q, prerequisites, recurring returns and costs are hypothetical. Policy selection is based on synthetic audits whose optimum is accessible to the evaluator; the policy is granted no access to ground truth before operational decisions. Results are conditional on the initial 72 worlds and do not constitute thousands of independent worlds.

External validity is more limited still. Economic values, rarity, transfer and success coefficients, unit costs and reinvestment rules are exploratory assumptions. Actual technologies, skills, institutions, financing constraints and demanders are not modeled in their entirety. Results are not performance rates of Martinican teams, nor forecasts of prices, GDP or budgets. Sample sizes, seeds and intervals are documented, but do not cover structural errors. Independent replication, comparison with the best classical solvers at equal information and resources, and prospective evaluation on real problems are necessary. Statistical replication of S9–S11b and the large S12 sample reduce Monte Carlo uncertainty, not specification bias. Targeted checks at 800 are not full trajectories. P1R and P1F improve comparator relevance at equal methods, but S12 is a six-action task model without actual cross-sector development strategy. Organizational costs and frequency of common structures are not calibrated.

The central hypothesis would be weakened if, in sufficiently complex real problems and correctly calibrated contexts, an AI-augmented professional reference achieved performance comparable to MTI at lower cost; if transferred capabilities required as much validation as rebuilding them; if meta-learning cost exceeded resources released; or if reinvestment opened no new public-value possibilities. These criteria must be defined before evaluation to avoid altering comparators after observing results. The organization-specific hypothesis would be weakened if conventional or federated networks supplied comparable cognitive value at lower cost, as some S12 configurations suggest. Quality and safety criteria, incremental sharing costs, joint-strategy value and governance alternatives must be established before real pilots.

### 13.4. Experimental deployment and actual accounting

In accordance with the White Paper [15, Chapters 6, 9, 20–21, 23], start with a precise problem, an identified responsible party and existing data (existing-data-first), before adding instrumentation. The three domains studied are candidates, not an obligation to launch simultaneously. For each, set service and safety criteria, full costs, a strong professional reference and a stopping rule. Shadow mode compares LTAA proposals with teams' decisions without execution; any subsequent autonomy is bounded, progressive and revocable. Models must be validated on independent periods and sites.

A demanding comparison must also contrast classical tools, individual AI, pooled learning and enriched architectures with comparable resources. The LTAA could learn when to prefer a physical model, statistical model, expert or experiment. Computing time, validation delay, acquisition and maintenance costs, reuse savings and net effects must be measured. This study's benchmarks test several of these mechanisms without claiming to represent all externalities or endogenous territorial states. P1R and P1F must be retained as demanding organizational references in future pilots.

*Table 77 — Items of future full economic accounting.*

| Item to quantify in real conditions | Proposed estimation basis |
| --- | --- |
| Team and expertise | FTE × fully loaded cost; MIN missions × mean cost |
| Data and models | Licenses, instrumentation, integration and maintenance |
| Computing and AI | Computing hours, model use, storage |
| Validation and deployment | Pilots, audits, security, training and support |
| Savings and value | Avoided studies, service gains, reduced losses, non-monetary benefits |

Cost evaluation must distinguish the common foundation from incremental costs of each module: personnel, tools and computing, data, construction and updating of models, security, validation, training and support. Hourly savings must be valued according to the actual avoided use or resource reallocation. A reinvested euro is no longer available as a budgetary saving; its return must be measured separately. Accounting must prevent artificial accumulation of the value of knowledge, decisions derived from it and revenues already produced.

For MIN, a pilot of 100 micro-missions is proposed: twenty in each of water, energy, logistics, blue economy and governance. In each domain, four missions concern public knowledge, four modeling, four validation and contextualization, four access to non-public information, and four access to actors or equipment. Modalities are AI alone with authorized tools, expert alone, AI-assisted expert and AI selectively using MIN. Specifications, acceptance criteria, timelines and resources are defined before testing; evaluation is independent and blind where possible. Costs, quality, novelty, reliability, feasibility, errors, lead time and reusability are recorded. Stratification does not yet represent the natural frequency of demands. The protocol is supplied as a supplement; no actual micro-mission has been performed.

Initial sectoral pilots must compare MTI's shadow mode with professional practices and reference solvers. Recommendations will not be automatically executed. Human decision-makers determine service and equity criteria, environmental constraints and structural decisions. Data must respect authorizations, property rights, confidentiality, cybersecurity and competition. Knowledge sharing must enable withdrawal of an invalid capability, version tracking and reversibility. The LTAA can then select learning according to expected return while measuring residual value.

### 13.5. Research program: operational validation and an endogenous loop

Replay S10 establishes a first conditional coupling between learning productivity, reinvestment and economic value. The next step must integrate global trajectory planning, production of new non-predefined games and learning of structures from capabilities actually acquired within one system. Professional teams with and without AI must be compared on actual Martinican operational problems; computing and validation costs measured; transferability evaluated on independent instances; and value functions calibrated. Audits must be able to assess a solution without artificial access to an exact optimum. A preregistered prospective evaluation, followed by factorial sensitivity study, will test break-even thresholds and conditions for frugal MTI. A complementary avenue consists of integrating TLA symbolic compilers and large language models (LLMs): formalizing knowledge records, contextualizing and prospective blind validation. A preregistered protocol, with cryptographic sealing of criteria and expected results before evaluation, will allow their contribution to be tested independently of statistical benchmarks. No result from this avenue is claimed here. S11 establishes conditional feasibility of initial statistical routing, but neither continuous improvement of the selector on operational problems nor profitability of its descriptors is demonstrated. Future pilots must measure actual frequency of common structures and identification costs, test quality constraints and distinguish public information, local context and external know-how. Intermediate spaces (sectors, interprofessional groups, public-private cooperation) must be evaluated as deployment configurations in their own right. Local and federated pooling can be compared with territorial pooling, then the specific value of joint interventions measured, without rewarding the highest integration level a priori. A future comparison of deep reinforcement learning algorithms with the best exact or heuristic solvers, at comparable information and costs, will test the Game Learning inspiration more directly.

## 14. Conclusion

The objective of Martinique Territoire Intelligent is not to replace stakeholders with AI, nor to multiply analyses produced. It is to establish a collective architecture capable of transforming problems into knowledge, knowledge into capabilities, capabilities into reproducible solutions, and solutions into value. Intensive learning in a world model can rapidly produce a problem-solving capability; its mastery has value only within its domain of validity. Reuse, combination and learning common structures transform this capability into territorial cognitive capital.

The benchmarks reveal three structuring findings: the value of game mastery increases when interdependencies become decisive; capability acquisition can shift the territorial optimum; and capitalizing on learned structures can substantially reduce the number of observations required and improve relearning after structural change. They also show that simple models saturate, systematic expertise may be costly and counterproductive, and a comparator already organized around strategic learning may match the enriched architecture. They demonstrate neither Martinique's actual economic growth nor systematic superiority of P5 over P4R. The strategic comparison without/with MTI (P0/P1 versus P5) must remain distinct from attribution of effects between partial architectures (P3C, P4, P4R and P5). Comparable performance of P4R and P5 may point toward a more frugal system; it is insufficient either to refute or validate MTI profitability relative to the scenario without MTI. Economic replay S10 also shows that observation savings can be reinvested to increase candidate capability assets and net value in transferable environments. In the stable regime, P5-B gains 46.53 units from reinvestment relative to the same method without reinvestment; in the regime without strong common structure, P5 loses value relative to the references. Transfer profitability is therefore conditional and requires selection of methods and expenditures. P5 without MIN is slightly more profitable than P5 in this replay's expertise proxy; the finding does not apply to all possible MIN missions. The fixed-space control also shows that P3C can be economically preferable to P5 (773.8 versus 719.2 units of net increment). In the 360-family graph, the −25.9-unit difference versus P4R is not statistically established. The exact control in Section 8.1 achieves 99.50% of optimal value with P3C information in a simple structure. These counterexamples preclude attributing general superiority to Game Learning; model fidelity and problem structure are decisive.

Finally, S11 shows that a learning territory can, in a mixed synthetic environment, identify a substantial share of contexts where acquired structures are reusable. Selection reduces the risk of inappropriate transfer, but incurs its own costs and may be less profitable than systematic transfer. In the central scenario with 50% initial related probability, selective P5 obtains 148.31 net units versus 95.01 for P1 and 100.88 for P4R; systematic P5 reaches 163.38 with lower mean quality and stock. Full allocation of training costs eliminates the selective advantage over P1. Retention of prior methods, transfer relevance, detection cost and quality constraints must therefore be assessed jointly. The objective is not to systematically impose the richest architecture, but to identify the collective configuration producing the most value under the territory's actual conditions.

Replications on new worlds reinforce the conditional results of meta-learning, resilience and economic replay. S12 provides a more demanding control: a hundred actors have the same methods, targeting and reinvestment rule. On 4,000 worlds, central costs lead selected policies to favor local learning and P5 loses about 72 units relative to P1R. Under exploratory assumptions of organizational costs divided by four and broad sharing, P5's net value exceeds P1R by 29.52 units and P1F by 7.04 in the fully transferable regime. These modest gains do not establish general superiority, and federation may be a relevant solution. The test does not measure all collective intelligence through integration, in particular creation of new strategies and activities requiring multiple actors. The actual value of MTI relative to a high-performing conventional organization remains a hypothesis to test, not a validated conclusion of profitability.

The proposed contribution is methodological: evaluate territorial intelligence production by its quality, cost, transferability, ability to open new possibilities and capacity for renewal. The ultimate purpose remains that of the White Paper: strong cognitive autonomy, bounded decision-making autonomy, serving quality of life, resilience, public value and living systems. A decisive step will be validation on actual Martinican operational problems and endogenous integration of the two games in an architecture that updates its models from capabilities actually acquired. The first economic coupling of meta-learning and reinvestment is tested here, but its calibration and proof of actual profitability remain open. The aim is to learn not only to play existing games as well as possible, but also to construct, master and reuse new games that make better development trajectories possible.

## References

[1] Brown, T. B. et al. (2020). Language Models are Few-Shot Learners. NeurIPS 33. https://arxiv.org/abs/2005.14165

[2] Silver, D. et al. (2018). A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play. Science, 362, 1140–1144. https://doi.org/10.1126/science.aar6404

[3] Schrittwieser, J. et al. (2020). Mastering Atari, Go, chess and shogi by planning with a learned model. Nature, 588, 604–609. https://doi.org/10.1038/s41586-020-03051-4

[4] Hafner, D. et al. (2025). Mastering diverse control tasks through world models. Nature, 640, 647–653. https://doi.org/10.1038/s41586-025-08744-2

[5] Pan, S. J. & Yang, Q. (2010). A Survey on Transfer Learning. IEEE TKDE, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191

[6] Zheng, S. et al. (2022). The AI Economist: Taxation policy design via two-level deep multiagent reinforcement learning. Science Advances, 8(18). https://pubmed.ncbi.nlm.nih.gov/35507657/

[7] Janner, M., Fu, J., Zhang, M. & Levine, S. (2019). When to Trust Your Model: Model-Based Policy Optimization. NeurIPS 32. https://arxiv.org/abs/1906.08253

[8] DEAL Martinique (2023). Eau potable. https://www.martinique.developpement-durable.gouv.fr/eau-potable-a43.html

[9] Observatoire SISPEA (2024). Agence Martinique, 2024 data. https://services.eaufrance.fr/agence/08/2024

[10] US EPA. EPANET — Application for Modeling Drinking Water Distribution Systems. https://www.epa.gov/water-research/epanet

[11] EDF Martinique (2024). Bilan 2023 et perspectives 2024, 27 March. https://www.edf.mq/edf-en-martinique/l-actualite-en-martinique/toutes-les-actualites/bilan-2023-et-perspectives-2024

[12] Vázquez-Canteli, J. R., Dey, S., Henze, G. & Nagy, Z. (2020). CityLearn: Standardizing Research in Multi-Agent Reinforcement Learning for Demand Response and Urban Energy Management. Preprint. https://arxiv.org/abs/2012.10504

[13] Bilionière, M. & Salibekyan-Rosain, Z. (2023). En Martinique, les produits alimentaires sont 40 % plus chers qu’en France métropolitaine. Insee Analyses Martinique, 63, 11 July 2023 (2022 data). https://www.insee.fr/fr/statistiques/7649202

[14] Préfecture de la Martinique (2024). Protocole d’objectifs et de moyens de lutte contre la vie chère (signed 16 October 2024). https://www.martinique.gouv.fr/Actualites/Protocole-d-objectifs-et-de-moyens-de-lutte-contre-la-vie-chere

[15] Tanic, É. (2026). Martinique Territoire Intelligent — Livre blanc : transformer les contraintes insulaires en capacités grâce à l’intelligence artificielle et à l’intelligence collective. Also published under the title Et si l’IA pouvait rendre un territoire plus intelligent ? La Martinique comme territoire apprenant à l’âge de l’intelligence artificielle. Version de référence V7b, 97 p. de texte paginé, fournie par l’auteur.

[16] Tanic, É. (2026). TLA — Territorial Learning Architecture: an open research architecture for AI-assisted territorial learning. Research repository: https://github.com/emiletanic/territorial-learning-architecture. DOI stated in the repository README : https://doi.org/10.5281/zenodo.22923636 (notice Zenodo non consultable lors du contrôle).

[17] Romer, P. M. (1990). Endogenous Technological Change. Journal of Political Economy, 98(5, Part 2), S71–S102. https://doi.org/10.1086/261725

[18] Cohen, W. M. & Levinthal, D. A. (1990). Absorptive Capacity: A New Perspective on Learning and Innovation. Administrative Science Quarterly, 35(1), 128–152. https://doi.org/10.2307/2393553

[19] Teece, D. J., Pisano, G. & Shuen, A. (1997). Dynamic capabilities and strategic management. Strategic Management Journal, 18(7), 509–533. https://doi.org/10/d9mr5f

[20] Weitzman, M. L. (1998). Recombinant Growth. Quarterly Journal of Economics, 113(2), 331–360. https://doi.org/10.1162/003355398555595

[21] Vaccaro, M., Almaatouq, A. & Malone, T. W. (2024). When combinations of humans and AI are useful: A systematic review and meta-analysis. Nature Human Behaviour, 8, 2293–2303. https://doi.org/10.1038/s41562-024-02024-1

[22] Si, C., Yang, D. & Hashimoto, T. (2025). Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers. ICLR. https://arxiv.org/abs/2409.04109

[23] Brodeur, A. et al. (2026). AI-assisted teams outperform AI-led teams but not human-only teams in assessing research reproducibility in quantitative social science. Proceedings of the National Academy of Sciences, 123(22), e2524747123. https://doi.org/10.1073/pnas.2524747123 Correction éditoriale signalée : https://pubmed.ncbi.nlm.nih.gov/42406974/.

[24] Hospedales, T., Antoniou, A., Micaelli, P. & Storkey, A. (2022). Meta-Learning in Neural Networks: A Survey. IEEE Transactions on Pattern Analysis and Machine Intelligence, 44(9), 5149–5169. https://doi.org/10.1109/TPAMI.2021.3079209

### Data availability, reproducibility and transparency

Programs, seeds, parameters, raw results and instructions for the twelve benchmarks are provided in the self-contained archive TAL_MTI_materiel_supplementaire_V014.zip, dated 30 November 2026. The final table identifies archives by benchmark. Technical archive codes serve reproduction and are not references to other manuscripts. Replicated S9–S11 and S12 are combined in subfolder S12_repliques/TAL_V014_reproductibilite.zip: Python scripts, paired files, detailed results, seeds, checks and SHA-256 fingerprints. The user manual and additional reproduction instructions are attached. Checks verify accounting identities, sample sizes, finite results and absence of duplicates. Samples, dependencies and limitations are documented. Results are reproducible conditional on the parameters and do not constitute external validation. The reference research repository is https://github.com/emiletanic/territorial-learning-architecture; at the time of the French manuscript's preparation, its files had not yet been deposited there. Dated public archiving (Zenodo or equivalent repository), link verification and final author validation remained steps prior to submission.

*Table 78 — Correspondence between sections and technical archives in the self-contained supplement.*

| Sections | Experiment / file |
| --- | --- |
| 4 | Initial controls, sharing, transfer, intensive training — S1 scripts and CSVs; technical archives 02–04. |
| 5–6 | Sectoral engines, replay and accounting scenario — S2 (04b and TAL_economies_apprentissage.csv). |
| 7 and 10.1–10.2 | Restricted/expanded graphs, external-method test — S3 (05). |
| 8 | Simple and dense interactions, replication, reuse — S4 (06). |
| 9.1–9.3 | Equal-horizon planning, policy library, meta-selection — S5 (07). |
| 9.4 | Coupling trajectories and capabilities — S6 (08). |
| 10.3–10.5, 13.4 | Recombination, MIN selection and micro-mission protocol — S7 (09). |
| 11.1–11.2 | Statistical structure transfer — S8 (010). |
| 11.3–11.5 | Continuous meta-learning — S9 (011). |
| 11.6–11.9 | Dynamic replays, expanded comparison and reinvestment — S10 (TAL_V012_reproductibilite.zip). |
| 11.10 | Mixed worlds and selective activation, conditioning on direct information, costs and ablations — S11 (TAL_S11_reproductibilite.zip). |
| 12.1–12.4 | Replications of S9, S10a/S10b and S11b — S12_repliques/TAL_V014_reproductibilite.zip; scripts replicate_s9.py, s9_targeted.py, replay_s9_s10.py, s11_replay.py and s11_targeted.py. |
| 12.5–12.10 | S12: organization, P1R comparator and P1F federation — same archive; s12_original.py, s12_sensitivity.py and s12_*.csv files. |
| Reproduction appendix | TAL simulation user manual (benchmarks S1–S11) and S12/replication supplement (README, quick-start guide and instructions in archive). |

Statement on the use of artificial intelligence: the design of this research, formalization of hypotheses, development of experimental protocols, programming of simulations, analysis of results, bibliographic research and drafting of the manuscript benefited from assistance by ChatGPT in an iterative process involving the author and artificial intelligence. DeepSeek, Gemini and Perplexity were also consulted for critical reviews; their observations led notably to strengthened comparators, presentation of counterexamples, qualification of Game Learning, explicit denominators and increased sample sizes. These reviews do not constitute independent scientific expertise or peer review. The author defined the scientific directions and retains intellectual and editorial responsibility for the manuscript. AI is not considered a co-author. Programs, synthetic data, results and methodological documents are available in the supplementary scientific materials for critical examination and reproduction. The field protocol has not been executed.
