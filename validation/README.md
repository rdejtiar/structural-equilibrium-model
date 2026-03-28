# Validation: Historical Backtesting

This directory contains the backtesting framework for model validation.

## Methodology

The model is validated against three structurally distinct temporal windows:

### Window 1: Cold War Era (1970–1990)
- **Train on**: Data up to 1970
- **Validate against**: 1970–1990
- **Characteristics**: Sustained growth, middle-class expansion, bipolar geopolitics

### Window 2: Globalization (1990–2010)
- **Train on**: Data up to 1990
- **Validate against**: 1990–2010
- **Characteristics**: Post-Cold War globalization, China's rise, financialization

### Window 3: Fragmentation (2010–2025)
- **Train on**: Data up to 2010
- **Validate against**: 2010–2025
- **Characteristics**: Geopolitical fragmentation, pandemic, populist backlash, conflict resurgence

## Validation Criteria

The model must capture **directional trends** across all three windows. Specifically:

- Direction and approximate magnitude of inequality changes
- Consumer market expansion patterns
- Elite behavior shifts (extraction vs. redistribution)
- Popular satisfaction trends and their effects on stability

## Critical Test

The model should demonstrate that periods of redistribution (1945–1975) produced better outcomes even for top wealth deciles than periods of maximum extraction (Gilded Age, post-1980 neoliberal era).

**Data sources for this test**: Piketty's World Inequality Database, Milanovic's global income distribution data.

## Falsification

If the model cannot reproduce Scheidel's historical pattern (catastrophe as primary leveling mechanism), its forward projections lack credibility. If it reproduces the pattern but fails to show a structural shift under current conditions, that constitutes evidence against the paper's hypothesis.
