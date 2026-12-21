# TLA — Territorial Learning Architecture

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22923636.svg)](https://doi.org/10.5281/zenodo.22923636)

### An open research architecture for AI-assisted territorial learning

*Un programme de recherche ouvert sur l'intelligence artificielle, la planification urbaine et l'apprentissage territorial.*

> **A learning territory should know what it has already learned, recognize what it does not know, choose how to learn it, and reuse experience without erasing contextual differences.**

TLA is a socio-technical architecture for AI-assisted territorial governance and problem solving. It originated in the *Martinique Territoire Intelligent* work and is now proposed as an open research architecture that can be discussed, implemented and tested in other contexts.

TLA is organized around two design patterns:

- **AER — Adaptive Evidence Routing:** determine how much additional evidence a decision actually needs, then route the problem toward the least costly reliable source of that evidence.
- **CAER — Context-Aware Experience Reuse:** reuse past experience only after examining contextual differences that may alter its outcome; choose among **Reuse**, **Adapt**, and **Re-experiment**.

## Core architecture

\`\`\`mermaid
flowchart LR
    P[Territorial problem / decision] --> AER[AER: What evidence is still missing?]
    AER --> E[Evidence Memory]
    AER --> K[Compiled Knowledge]
    AER --> H[Human Expertise]
    AER --> R[Tool-assisted Reasoning]
    AER --> X{Comparable experience?}
    X -->|Yes| CAER[CAER]
    CAER --> U[Reuse]
    CAER --> A[Adapt]
    CAER --> RE[Re-experiment]
    AER --> M[Micro-experiment]
    E --> D[Decision / public action]
    K --> D
    H --> D
    R --> D
    U --> D
    A --> D
    RE --> M
    M --> D
    D -->|Observed outcome| EM[Experiential Memory]
\`\`\`

## Three complementary memories

| Memory | Main question | Typical implementation |
|---|---|---|
| **Evidence Memory** | What do the sources say? | RAG, search, documentary repository |
| **Compiled Knowledge Memory** | What do we currently know? | Wiki, GraphRAG, knowledge graph, structured synthesis |
| **Experiential Memory** | What have we actually tried? | Structured experience records |

**Safety principle:** no important compiled knowledge without a recoverable path back to evidence.

## What TLA claims — and what it does not

TLA proposes design rules and an architecture. It does **not** currently claim that AER is an optimal metareasoning algorithm, that CAER automatically establishes causal transportability, or that any one memory technology is universally superior.

The purpose of this repository is to make the architecture explicit enough to be criticized, implemented in different ways, and tested.

## Publications scientifiques / Research papers

**Artificial Intelligence (AI) · Urban Planning · Spatial Planning · Territorial Intelligence**

*Intelligence artificielle · Planification urbaine · Aménagement du territoire · Intelligence territoriale*

Les textes intégraux disponibles sont accessibles directement ci-dessous. / Full texts currently available are linked below. Translations not yet published are explicitly identified.

| Publication | Français | English |
|---|---|---|
| **TLA 1** — Architecture d'apprentissage territorial / Territorial Learning Architecture (September 2026) | [Lire l'article intégral](docs/TLA_FR.md) · [PDF](docs/TLA_Territorial_Learning_Architecture_FR_final.pdf) (traduction française validée par l’auteur le 1er décembre 2026) | [Read full article](docs/TLA.md) · [PDF](docs/TLA_Territorial_Learning_Architecture_EN_v2a.pdf) |
| **TLA 2** — Du routage des preuves à l'apprentissage territorial collectif / From Evidence Routing to Collective Territorial Learning (October 2026) | [Lire l'article](tla2/TLA2_Article_FR.md) · [PDF](tla2/TLA2_Article_FR.pdf) | [Read full article](tla2/TLA2_Article_EN.md) · [PDF](tla2/TLA2_Article_EN.pdf) |
| **TAL–MTI V0.14** — Et si un territoire apprenait à devenir plus intelligent ? / What if a Territory Learned to Become More Intelligent? (November 2026) | [Lire l'article intégral](research/tal-v0.14/TAL_MTI_Article_V014_FR.md) · [PDF](https://github.com/emiletanic/territorial-learning-architecture/releases/download/tal-v0.14/TAL_MTI_article_scientifique_V014.pdf) | [Read full article](research/tal-v0.14/TAL_MTI_Article_V014_EN.md) · [PDF](https://github.com/emiletanic/territorial-learning-architecture/releases/download/tal-v0.14/TAL_MTI_article_scientifique_V014_EN_final.pdf) (AI-assisted translation; author review pending) |

- [TLA 2 — dossier bilingue / bilingual publication package](tla2/README.md)
- [TAL–MTI V0.14 — résumés bilingues, guide de lecture / bilingual abstracts, reading guide](research/tal-v0.14/README.md)
- [TAL–MTI V0.14 — manuel et données de reproductibilité / manual and reproducibility materials](https://github.com/emiletanic/territorial-learning-architecture/releases/tag/tal-v0.14)

**Statut scientifique / Research status:** travaux exploratoires et propositions d'architecture, sans validation empirique complète. / Exploratory research and architecture proposals, without full empirical validation.

**Politique documentaire / Publication policy:** target French and English full-text Markdown and PDF, bilingual keywords and translated figures, with reproducibility materials where applicable. Les documents déjà archivés restent inchangés ; les traductions et compléments sont identifiés séparément. / Archived documents remain unchanged; translations and additions are identified separately.

### Thématiques de recherche / Research keywords

Artificial Intelligence; Urban Planning; Spatial Planning; Territorial Intelligence; Collective Intelligence; Territorial Governance; Simulation-Based Learning; Game Learning; Meta-Learning; World Models; Cognitive Capital; Knowledge Management; Monte Carlo Simulation; Decision Support; Regional Development; Island Development.

Intelligence artificielle ; planification urbaine ; aménagement du territoire ; intelligence territoriale ; intelligence collective ; gouvernance territoriale ; apprentissage par simulation ; apprentissage par le jeu ; méta-apprentissage ; modèles du monde ; capital cognitif ; gestion des connaissances ; simulation de Monte-Carlo ; aide à la décision ; développement régional ; développement insulaire.

## Research documentation / Documentation scientifique

Focused documents:

- [Adaptive Evidence Routing (AER)](docs/AER.md)
- [Context-Aware Experience Reuse (CAER)](docs/CAER.md)
- [The three memories](docs/memories.md)
- [Governance and drift control](docs/governance.md)
- [Open research questions](research/open_questions.md)

## Initial design context

TLA emerged from the proposal for a **learning territory capable of learning how to learn in Martinique**, developed in:

**Tanic, É. (2026). _Martinique Territoire Intelligent_. Independently published. ISBN 979-8175326957. ASIN B0HKGKGFGD.**

https://www.amazon.fr/dp/B0HKGKGFGD

Martinique is the initial design context, not the boundary of the architecture.

## Contributing

Criticism, alternative formulations, reference implementations, case studies and proposals for evaluating AER or CAER are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Open questions are tracked as GitHub Issues.

## Citation

**Author / Auteur:** Émile Tanic — [ORCID 0009-0005-0907-2187](https://orcid.org/0009-0005-0907-2187).

A machine-readable citation is provided in [CITATION.cff](CITATION.cff).

Suggested citation:

> Tanic, É. (2026). *TLA — Territorial Learning Architecture: An AI-Assisted Learning Architecture for Territories*. Open research architecture. https://doi.org/10.5281/zenodo.22923636

## License

Text, diagrams and documentation are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE](LICENSE).

---

**Status:** open research architecture. The design patterns are proposed for discussion and testing; their performance is not presented as already demonstrated.
