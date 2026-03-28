# Contributing to Structural Equilibrium Model

Thank you for your interest in contributing. This project is designed for open collaboration across disciplines.

## How to Contribute

### 1. Start with the Paper

Before contributing, please read the [white paper on SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6485578) to understand the theoretical framework. This ensures contributions align with the model's design principles.

### 2. Types of Contributions

**Theoretical contributions:**
- Identify gaps or weaknesses in the model's assumptions
- Propose additional variables or feedback loops with empirical justification
- Suggest alternative formulations for agent behavior rules
- Point out relevant literature not yet incorporated

**Technical contributions:**
- Implement or refine simulation modules
- Build data pipelines from open sources
- Develop the backtesting framework
- Create visualizations and the interactive frontend
- Write tests

**Data contributions:**
- Identify and integrate relevant open datasets
- Clean, validate, or extend existing data
- Develop derived indicators

**Review and critique:**
- Stress-test assumptions and causal relationships
- Identify potential sources of bias or overfitting
- Challenge the model's conclusions — adversarial critique is valued

### 3. Process

1. **Open an issue** describing what you want to work on
2. **Discuss** the approach before investing significant time
3. **Fork the repository** and create a feature branch
4. **Submit a pull request** with clear documentation of changes and reasoning
5. **Review** — all PRs are reviewed for alignment with design principles

### 4. Code Standards

- Python 3.10+
- Follow PEP 8 conventions
- Document all assumptions explicitly in code comments
- Include unit tests for new functionality
- Use type hints

### 5. Documentation Standards

Every model parameter must document:
- What it represents
- Its data source or justification
- Its range of plausible values
- Its sensitivity — how much do outputs change when this parameter varies?

## Neutrality Protocol

This project follows a neutrality protocol inspired by Wikipedia's NPOV policy:

- **All assumptions must be documented and adjustable.** No hardcoded conclusions.
- **The model must be capable of producing results that contradict its own hypothesis.** If it can't, something is wrong.
- **Adversarial contributions are welcome.** If you believe the model's thesis is wrong, help us build the case — the model should be able to show that too.
- **No ideological capture.** Contributions that attempt to engineer predetermined conclusions will not be merged.

## Communication

- **Issues**: For bug reports, feature requests, and theoretical discussions
- **Pull Requests**: For code and documentation contributions
- **Email**: ricardo.dejtiar@gmail.com for private correspondence

## Code of Conduct

Be respectful, be rigorous, be honest. This project values intellectual integrity above all else. Disagreement is welcome; personal attacks are not.
