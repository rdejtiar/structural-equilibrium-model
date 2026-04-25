# Research Questions

This document records testable research questions that the Structural Equilibrium model is designed to explore. Each question is formulated to be answerable through scenario analysis once the corresponding modules are implemented.

The questions are versioned and dated. Adding new ones is expected; modifying existing ones should be done with a brief note explaining why.

---

## RQ-01 — Violent Reset vs. Institutional Reset

**Date added:** April 2026
**Source:** White paper v9, Section 8 (seventh risk)
**Status:** Open — pending implementation of Elite Dynamics Module + Popular Satisfaction Module integration

### Background

Scheidel (2017, 2024) identifies four mechanisms that have historically produced significant compression of inequality: mass-mobilization warfare, transformative revolution, state collapse, and catastrophic plague. All four share a common feature — they operate through the abrupt destruction of incumbent elite power.

The contemporary historical record, however, contains episodes that produced significant disruption of incumbent arrangements **without** reaching the threshold of mass violence Scheidel's typology requires. Three frequently cited cases:

- **Spanish transition (1975–1978):** Negotiated dismantling of the Franco regime, with significant elite turnover and institutional reconstruction, without civil war.
- **Georgian Rose Revolution and subsequent reforms (2003–2012):** Forced replacement of an entrenched corrupt elite through mass mobilization and rapid institutional rebuilding (police force replacement, judicial reform, anti-corruption agencies), without mass violence.
- **Iceland's post-2008 prosecution of banking elites:** Unusual willingness to prosecute and imprison senior financial actors, breaking the elite immunity that prevailed elsewhere after the 2008 crisis.

Whether these constitute a **fifth, distinct mechanism** ("institutional reset without mass violence") or merely **lower-intensity variants** of Scheidel's existing categories is contested in the literature.

### Why this matters for the model

The white paper's central argument is that the consumer market constraint operates as a slow-moving structural pressure on elite incentives. If this pressure ever produces an equilibrium shift, the shift would more plausibly resemble the institutional-reset pattern than the violent-reset pattern — the structural pressure does not itself supply the conditions for war, revolution, or state collapse.

If the institutional-reset category is real and distinct, the model can in principle identify the parameter configurations that favor it. If it is not — if every observed "peaceful" reset turns out, on inspection, to be a low-intensity variant of one of Scheidel's four — then the central argument faces a sharper objection: the consumer market constraint may produce pressure but not provide a non-violent release valve, and the realistic options collapse to (a) one of Scheidel's catastrophes or (b) the illiberal equilibrium described in Section 2.5.2.

### Testable formulation

Implement a classifier in the model that assigns each historical equilibrium-shift episode to one of three trajectories:

1. **Violent reset** — one or more of Scheidel's four mechanisms is dominant.
2. **Institutional reset without mass violence** — significant elite turnover and institutional reconstruction occurs without crossing a violence threshold to be defined (candidate threshold: deaths attributable to the political transition fall below a specified rate per 100,000 population, sustained over the transition period).
3. **Illiberal stabilization** — incumbent elite arrangement persists and adapts through institutional capture, information control, and external revenue substitution (Section 2.5.2).

Then run the model under contemporary parameter configurations (demographic contraction + automation + consumer market saturation + ecological constraint) and report the distribution of trajectories across the parameter space.

### Specific sub-questions

- **RQ-01a:** Under what parameter configurations does structural pressure from the consumer market constraint resolve into trajectory (2) rather than trajectory (1)?
- **RQ-01b:** Under what parameter configurations does it resolve into trajectory (3)?
- **RQ-01c:** Are there parameter configurations under which the consumer market constraint produces no equilibrium shift at all, sustaining extraction indefinitely? If so, what variables distinguish these configurations from those that do produce a shift?
- **RQ-01d:** Does the model's assignment of historical episodes (Spain 1975–78, Georgia 2003–12, Iceland post-2008) to trajectory (2) survive sensitivity analysis on the violence threshold? If small changes in threshold reclassify these cases as low-intensity Scheidel mechanisms, the institutional-reset category is methodologically fragile.

### Required modules

- Elite Dynamics Module (with threat-perception decomposition per Section 2.2.1)
- Popular Satisfaction Module (with information-access dependency)
- Resource and Climate Module (for ecological constraint coupling)
- An episode classifier — not currently in the v0 module skeleton; needs to be specified

### Honest framing

The honest answer this research question may produce is that the contemporary configuration permits **any** of the three trajectories, and the model's principal contribution is to map which parameter values favor which trajectory — not to predict which one will occur. This is consistent with the coordinative-not-predictive framing established in v8 of the white paper.

---

## Conventions for adding research questions

Each entry should include:

- A short title and unique ID (`RQ-NN`)
- Date added and source (paper section, conversation, external paper, etc.)
- Status (Open / In progress / Resolved / Abandoned, with date of last status change)
- Background — what makes this a question rather than a settled point
- Why it matters for the model — connection to the central argument
- Testable formulation — how the model would actually answer it
- Sub-questions if the main question is too broad to operationalize directly
- Required modules
- Honest framing — what the answer might look like, including null results

When a question is resolved or abandoned, leave the entry in place and update the status. The trail of how the model's questions evolved is itself part of the research record.
