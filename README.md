# Structural Equilibrium and the Consumer Market Constraint

**An open-source, agent-based simulation model exploring the structural incentives for global redistribution.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![SSRN Paper](https://img.shields.io/badge/SSRN-6485578-red.svg)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6485578)
[![Status](https://img.shields.io/badge/Status-Early%20Development-orange.svg)]()

---

## The Core Question

> Under what conditions is global redistribution beneficial even for the actors currently at the top of the hierarchy?

This project develops an agent-based model to explore whether structural conditions — demographic contraction, automation, and saturated consumer markets — create pragmatic incentives for redistribution that benefit all actors, including incumbent elites.

The argument is grounded not in moral philosophy but in structural economic logic: **elites need consumer markets, and consumer markets require consumers with purchasing power.** As mature economies contract demographically and automation reduces labor dependency, the only remaining source of significant market growth lies in the populations of the Global South and underserved demographics worldwide. Accessing that growth requires investment in human development — education, health, income, stability — which is functionally identical to what moral arguments for redistribution advocate.

## The Consumer Market Constraint

The standard automation narrative assumes that as production becomes automatable, populations become dispensable. This model challenges that assumption by identifying the missing variable: **consumption cannot be automated.** A factory can produce without workers, but it cannot sell without buyers. An AI can manufacture a product but cannot desire one.

This creates an irreducible structural dependency: elites need consumers. And consumers need purchasing power. The question is whether this dependency is strong enough, under current and projected conditions, to shift the equilibrium from extraction to redistribution.

## What This Model Does

The simulation integrates five modules that interact through feedback loops:

| Module | What It Models | Key Variables |
|--------|---------------|---------------|
| **Demographic** | Population structure by region | Working-age ratio, dependency ratio, consumer base, migration pressure |
| **Economic** | Production, trade, consumption | GDP, Gini coefficient, automation level, consumer market size |
| **Elite Dynamics** | Elite decision-making | Time horizons, loss aversion, inter-elite competition, threat perception |
| **Popular Satisfaction** | Population wellbeing | Income vs. expectations, services access, inequality perception, information access |
| **Resource & Climate** | Exogenous constraints | Resource availability, climate disruption, energy transition |

The model answers: **at what parameter values does the equilibrium shift from extraction-dominant to redistribution-dominant?** And how robust is that transition across different assumptions?

## Theoretical Foundations

The model builds on established research across multiple fields:

- **Elite Theory**: Michels (1911), Pareto (1901), Mosca (1896), Acemoglu & Robinson (2012) — power concentration as structural default
- **Historical Inequality**: Scheidel (2017, 2024), Piketty (2014), Milanovic (2016, 2025) — conditions for redistribution
- **Automation & Labor**: Acemoglu & Restrepo (2019, 2022) — task-based framework for automation's effects
- **Cooperation & Game Theory**: Axelrod (1984) — evolution of cooperative strategies
- **Complex Systems**: Agent-based modeling literature, Santa Fe Institute tradition

For the full theoretical framework, see the [white paper on SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6485578).

## Validation Approach

The model is validated through **historical backtesting** across three structurally distinct temporal windows:

- **Window 1**: Train on data up to 1970, validate against 1970–1990 (Cold War, middle-class expansion)
- **Window 2**: Train on data up to 1990, validate against 1990–2010 (globalization, China's rise)
- **Window 3**: Train on data up to 2010, validate against 2010–2025 (fragmentation, populism, pandemic)

A critical test: the model should demonstrate that periods of redistribution (1945–1975) produced better outcomes *even for top wealth deciles* than periods of maximum extraction (Gilded Age, post-1980).

**Falsification commitment**: If the model reproduces Scheidel's historical pattern (catastrophe as the primary leveling mechanism) but fails to show a structural shift under current conditions, that result constitutes evidence against the paper's hypothesis — and will be reported with equal rigor.

## Project Structure

```
structural-equilibrium-model/
├── README.md                  # This file
├── LICENSE                    # MIT License
├── CONTRIBUTING.md            # How to contribute
├── requirements.txt           # Python dependencies
├── setup.py                   # Package setup
├── model/                     # Core simulation code
│   ├── __init__.py
│   ├── simulation.py          # Main simulation engine
│   └── modules/               # Individual modules
│       ├── __init__.py
│       ├── demographic.py     # Demographic module
│       ├── economic.py        # Economic module
│       ├── elite_dynamics.py  # Elite behavior module
│       ├── satisfaction.py    # Popular satisfaction module
│       └── resources.py       # Resource & climate module
├── data/                      # Data sources and processed datasets
│   └── README.md              # Data documentation
├── validation/                # Historical backtesting
│   └── README.md              # Validation methodology
├── tests/                     # Unit and integration tests
│   └── README.md
└── docs/                      # Documentation and paper
    └── README.md              # Links to SSRN paper and references
```

## Current Status

This project is in **early development**. The white paper establishing the theoretical framework is published on SSRN. The simulation code is being developed.

### Roadmap

- [x] Theoretical framework and white paper
- [x] Paper published on SSRN
- [ ] Demographic module (MVP)
- [ ] Economic module (MVP)
- [ ] Elite dynamics module (MVP)
- [ ] Popular satisfaction module (MVP)
- [ ] Resource & climate module (MVP)
- [ ] Module integration and feedback loops
- [ ] Historical backtesting framework
- [ ] Interactive web interface (React frontend)
- [ ] Validation against Window 1 (1970–1990)
- [ ] Validation against Window 2 (1990–2010)
- [ ] Validation against Window 3 (2010–2025)

## Technical Stack

- **Modeling core**: Python 3.10+ with [Mesa](https://mesa.readthedocs.io/) (agent-based modeling framework)
- **Data processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Plotly
- **Frontend** (planned): JavaScript/React interactive scenario explorer
- **Data sources**: World Bank Open Data, UN Population Prospects, OECD Stats, Maddison Project, V-Dem, ACLED, IPCC, IEA

## Contributing

This is an open-source project designed for collaborative development. Contributions are welcome from researchers, developers, and domain experts across economics, political science, demographics, climate science, and complex systems modeling.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### What We Need

- **Economists** — to review and refine module assumptions and causal relationships
- **Agent-based modelers** — to help design agent behaviors and interaction rules
- **Data scientists** — to help with data pipeline, validation, and backtesting
- **Frontend developers** — to build the interactive scenario explorer
- **Domain experts** — in demographics, climate, geopolitics, or inequality research

## Design Principles

1. **Modularity** — Each module can be developed, tested, and validated independently
2. **Transparency** — All assumptions, causal relationships, and parameter weights are documented and adjustable
3. **Accessibility** — Usable by non-specialists through an interactive interface
4. **Intellectual honesty** — The model must be capable of producing results that contradict its own hypothesis

## Key References

- Dejtiar, R. (2026). [Structural Equilibrium and the Consumer Market Constraint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6485578). SSRN Working Paper.
- Acemoglu, D., & Robinson, J. A. (2012). *Why Nations Fail*. Crown Business.
- Acemoglu, D., & Restrepo, P. (2022). Tasks, Automation, and the Rise in U.S. Wage Inequality. *Econometrica*, 90(5).
- Milanovic, B. (2025). *The Great Global Transformation*. Allen Lane.
- Piketty, T. (2014). *Capital in the Twenty-First Century*. Harvard University Press.
- Scheidel, W. (2017). *The Great Leveler*. Princeton University Press.
- Vallejos, H. A., Nutaro, J. J., & Perumalla, K. S. (2018). An agent-based model of the observed distribution of wealth in the United States. *JEIC*, 13.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Contact

Ricardo Dejtiar — ricardo.dejtiar@gmail.com

## Aditional Note
See RESEARCH_QUESTIONS.md for the model's open research questions and how they connect to the white paper

*This project was developed with the assistance of large language models for structuring, drafting, and stress-testing. Intellectual direction, core hypotheses, and all editorial decisions are the author's. See the [methodological note](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6485578) in the white paper for details.*
