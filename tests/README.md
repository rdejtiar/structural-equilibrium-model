# Tests

Unit and integration tests for the simulation model.

## Running Tests

```bash
pytest tests/
```

## Test Structure

Tests will be organized to mirror the module structure:

```
tests/
├── test_demographic.py
├── test_economic.py
├── test_elite_dynamics.py
├── test_satisfaction.py
├── test_resources.py
├── test_integration.py      # Cross-module feedback loop tests
└── test_backtesting.py      # Validation framework tests
```
