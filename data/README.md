# Data Sources

This directory contains raw and processed data for the simulation model.

## Planned Data Sources

| Source | Variables | URL |
|--------|-----------|-----|
| UN Population Prospects | Age cohorts, fertility, mortality, migration by region | [population.un.org](https://population.un.org/wpp/) |
| World Bank Open Data | GDP, Gini, trade flows, consumption per capita | [data.worldbank.org](https://data.worldbank.org/) |
| OECD Stats | Working-age population, employment, productivity | [stats.oecd.org](https://stats.oecd.org/) |
| Maddison Project | Historical GDP per capita (for backtesting) | [rug.nl/ggdc](https://www.rug.nl/ggdc/historicaldevelopment/maddison/) |
| V-Dem | Political freedom, democracy indices | [v-dem.net](https://www.v-dem.net/) |
| ACLED | Conflict events, political violence | [acleddata.com](https://acleddata.com/) |
| IPCC | Climate projections, emissions scenarios | [ipcc.ch](https://www.ipcc.ch/data/) |
| IEA | Energy data, transition scenarios | [iea.org](https://www.iea.org/data-and-statistics) |

## Data Structure

```
data/
├── raw/              # Unmodified source data
├── processed/        # Cleaned and formatted for model input
├── derived/          # Computed indicators combining multiple sources
└── README.md         # This file
```

## Data Guidelines

- All data must come from open, verifiable sources
- Raw data files should never be modified — transformations go in `processed/`
- Every derived indicator must document its formula and source variables
- Data versioning: include download dates and source versions
