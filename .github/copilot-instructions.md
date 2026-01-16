## GitHub Copilot Instructions — Airline Discount ML

Purpose: Give AI agents the minimum context to work productively across the airline-discount-ml training project without guessing.

### Architecture Overview
- Core layers (airline-discount-ml/src/): data (SQLite access), models (pure ML, no I/O), agents (business logic), training (scripts/CLIs), mcp (Model Context Protocol tools), utils (config helpers).
- Data flow: [airline-discount-ml/src/data/database.py](airline-discount-ml/src/data/database.py) → pandas DataFrames → [airline-discount-ml/src/models/](airline-discount-ml/src/models/) → predictions joined back to inputs by index preservation.

### Key Components & Responsibilities
- Database: SQLite file at data/airline_discount.db; tables passengers, routes, discounts. Use Database.get_connection()/context managers, never raw sqlite3 outside the data layer. Initialize via `python -c "from src.data.database import init_database; init_database()"`.
- Models: Deterministic sklearn pipelines (random.seed(42); np.random.seed(42); random_state=42). DiscountPredictor enforces required columns distance_km, history_trips, avg_spend, route_id, origin, destination with ColumnTransformer + LinearRegression. PassengerProfiler builds those features, converts miles→km, excludes PII.
- Agents: Orchestrate database queries and models; keep business logic thin for training scenarios.
- Training scripts: [airline-discount-ml/src/training/train.py](airline-discount-ml/src/training/train.py) and evaluate.py wrap end-to-end workflows using the same pipelines and persist models via joblib.
- MCP servers: [airline-discount-ml/src/mcp/server.py](airline-discount-ml/src/mcp/server.py) exposes query_db, train_model, predict, evaluate so Copilot can drive workflows through MCP.

### Developer Workflows
- Setup: run `./setup.sh` (Mac/Linux) or `setup.bat` (Windows) from airline-discount-ml/; manual path is `pip install -e ".[dev]"` then init_database.
- Tests: `pytest tests/ -v` for full suite, `make test-cov` for coverage. Critical files live under [airline-discount-ml/tests/models/](airline-discount-ml/tests/models/) and validate schema checks, fitted-state guards, save/load round-trips, index preservation.
- Tooling: `make format` (black) and `make lint` (flake8); `make train`, `make evaluate`, and `make db-init` mirror the python entrypoints.
- Notebooks: launch `jupyter lab` or `make run-notebook`; select kernel "Python (airline-discount-ml)" and prepend repo parent to sys.path as in [airline-discount-ml/notebooks/exploratory_analysis.ipynb](airline-discount-ml/notebooks/exploratory_analysis.ipynb).

### Conventions & Guardrails
- Keep layer boundaries strict: models never import database code; agents bridge layers; notebooks stay exploratory.
- Input validation first: raise ValueError for empty or malformed DataFrames and RuntimeError if predict runs before fit. Preserve DataFrame indices when returning predictions.
- Synthetic-only data: never introduce passenger_id or other PII into model features; rely on schema columns defined in data/schema.sql.
- Determinism is required for repeatable training; do not change random_state defaults without approval.

### Instruction Stack Awareness
- Repo-wide guardrails live here; path-scoped rules under [.github/instructions/](.github/instructions/) apply automatically (models, data, agents, training, tests, notebooks). Respect those files before editing matching code.
- Custom chat agents in [.github/prompts/](.github/prompts/) include `/custom-instructions` and `/update-instructions` for generating or refreshing scoped guidance; reload the VS Code window after changes.

### Troubleshooting & Support
- Missing src imports: insert `sys.path.insert(0, str(Path().resolve().parent))` in notebooks, or confirm editable install.
- Database errors: rerun `make db-init` or the init_database one-liner, and confirm data/airline_discount.db exists.
- MCP failures: ensure synth-local server listens on 127.0.0.1:8010 and dependencies from setup scripts are installed.

Goal: Deliver fast, minimal diffs that honor the established architecture. When inputs or required columns are unclear, ask for clarification rather than inventing data.


### Additional notes
- Always first outline the plan before writing code.
- DO NOT make significant architectural changes without approval.
- ALWYAYS make sure that the python environment has been set up correctly before running any scripts or notebooks.
