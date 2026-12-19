# Agent Instructions — CATML (AutoML Platform)

> Working rules, validation commands, and documentation navigation for AI coding agents.

## Source of truth (read order)

1. **This file** — hard rules and validation.
2. **[`TASKS.md`](TASKS.md)** — operational status, priority tables and open backlog. Record milestone status there. Package version is always `src/automl/__init__.py`.
3. **[`.agent/progress.md`](.agent/progress.md)** — recent execution notes.
4. Feature specs/plans and [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) — design intent; if a banner conflicts with `TASKS.md`, **trust `TASKS.md`**.

## Navigation

- **System Architecture:** See [`ARCHITECTURE.md`](ARCHITECTURE.md). For strategic product, architecture and market roadmap, see [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) and [`docs/AutoML_Arquitectura_Tecnica.md`](docs/AutoML_Arquitectura_Tecnica.md).
- **Docs index (capabilities & evidence):** See [`docs/README.md`](docs/README.md).
- **Current Work & Backlog:** See [`TASKS.md`](TASKS.md).
- **Short-Term Memory & Progress:** See [`.agent/progress.md`](.agent/progress.md).
- **Developer Extension Guide:** See [`DEVELOPER_GUIDE.md`](DEVELOPER_GUIDE.md).
- **Feature Specs & Plans:** See [`docs/features/`](docs/features/) (e.g. [`feature-discovery`](docs/features/feature-discovery/spec.md), [`catml-explore`](docs/features/catml-explore/plan.md), [`agentic-system`](docs/features/agentic-system/README.md)).
- **Experiment Recipes (Explore → reusable configs and interface parity):** [`docs/features/experiment-recipes/spec.md`](docs/features/experiment-recipes/spec.md), [`plan.md`](docs/features/experiment-recipes/plan.md), [ADR-009](docs/decisions/009-experiment-recipes-and-interface-parity.md).
- **Progressive Clean Architecture refactor:** [`docs/features/clean-architecture-refactor/spec.md`](docs/features/clean-architecture-refactor/spec.md), [`plan.md`](docs/features/clean-architecture-refactor/plan.md), [ADR-010](docs/decisions/010-progressive-clean-architecture-refactor.md), [agent brief PR1](docs/features/clean-architecture-refactor/agent-brief-pr1.md).
- **Data Preparation:** [`docs/features/data-preparation/spec.md`](docs/features/data-preparation/spec.md), [`plan.md`](docs/features/data-preparation/plan.md), [ADR-012](docs/decisions/012-data-preparation-subsystem.md) — dataset vs training_pipeline scopes; Propose ≠ Accept.
- **Workbench Labs:** [`docs/features/workbench-labs/plan.md`](docs/features/workbench-labs/plan.md), [ADR-011](docs/decisions/011-workbench-labs-modular-frontend.md). Check `TASKS.md` before scaffolding Vision/NLP labs. Wait for the tabular release gate to close.
- **Publish (TestPyPI/PyPI):** [`docs/publishing.md`](docs/publishing.md) — code gates vs human Trusted Publisher / Environments.
- **UI Design System (Tech Minimalista Premium):** See [`docs/design/tech-minimalist-brand-system.md`](docs/design/tech-minimalist-brand-system.md), [`docs/decisions/006-tech-minimalist-premium-brand-system.md`](docs/decisions/006-tech-minimalist-premium-brand-system.md) and historical spec [`docs/design/neo-industrial-ui-spec.md`](docs/design/neo-industrial-ui-spec.md).
- **Architectural Decisions (ADRs):** See [`docs/decisions/`](docs/decisions/).
- **Original Architectural Notes:** See [`docs/planning.txt`](docs/planning.txt).

---

## Validation Commands

Run from the repository root with the project virtual environment. Follow [CI](.github/workflows/ci.yml) for Python and Node versions, dependencies and job order. The test job installs `.[dev,mcp,agents,parquet]`.

```bash
# Python checks
.venv/bin/ruff check src/automl/domain src/automl/application
.venv/bin/mypy src/automl/domain src/automl/application

# Workbench and website checks after npm ci in each project
npm run lint:js
(cd website && npm run build)

# Full suite with the CI coverage threshold
.venv/bin/pytest --cov=automl --cov-report=term-missing --cov-fail-under=85

# Run a specific test suite
.venv/bin/pytest tests/test_v06_plugins.py

# Verify CLI entry point
.venv/bin/automl --help
.venv/bin/automl task list
```

The entire current test suite must pass before completing any task. Test coverage must remain >= 85%.

---

## Core Rules for Working in CATML

1. **Strict Dependency Direction (Hexagonal Architecture):**
   - `domain/` is pure Python (dataclasses, protocols, standard library).
   - **NEVER** import `scikit-learn`, `optuna`, `sqlite3`, `pandas`, or framework code inside `src/automl/domain/`.
   - Keep ML and storage dependencies in `plugins/`, `infrastructure/`, or `engine/`. Keep transport and UI dependencies in their `interfaces/` adapters.
2. **CQRS Separation:**
   - Use commands for operations. Prefer IDs or void for mutations. Preserve structured results where the contract requires them, such as preparation previews and validation reports.
   - Queries read state and return DTOs or primitives; they must have zero side effects.
   - Register each command and query in its [feature registry](src/automl/application/registries/). Wire new registries into `register_handlers` in [bootstrap.py](src/automl/application/bootstrap.py).
3. **Parity Principle:**
   - Route CLI, Python, REST, Workbench, MCP and agent operations through the application layer (`CommandBus`, `QueryBus`, `AutoMLWorkspace`). Keep equivalent operations consistent across interfaces. Never call models directly from adapters.
   - Route governed agent and MCP calls through [ToolExecutor](src/automl/application/agents/executor.py). Declare the tool effect (`READ`, `PROPOSE`, `MUTATE`) and preserve scope, permission, budget, approval expiry, idempotency and audit checks.
4. **Hypothesis-Driven Experimentation ("Propose ≠ Accept"):**
   - Feature selectors, planners, and agents propose candidates; they are only accepted into production or promoted to curated sets after verification by an `Experiment` producing measurable metrics.
   - For data preparation, use `dataset` for deterministic edits that produce a new immutable version. Steps that learn statistics require `training_pipeline`. Fit them on each training fold only to prevent leakage.
5. **Scoped Changes:**
   - Keep changes tightly scoped to the assigned task.
   - Do not modify unrelated files.
   - Reuse existing abstractions in `src/automl/domain/ports.py` before creating new ones.
6. **Task & Progress Updates:**
   - Check `TASKS.md` and `.agent/progress.md` before starting.
   - Update `TASKS.md` and `.agent/progress.md` upon completion or when pausing work.
7. **Cross-Agent Communication & Out-of-Scope Blackboard (GitHub Issues):**
   - **Pre-flight review:** Before starting any new task, run `gh issue list --label blackboard --state open` to inspect recent warnings, discovered edge cases, or alerts left by other developers or agents.
   - **Out-of-Scope Reporting Protocol:** If during your work you identify a bug, code smell, design limitation, performance bottleneck, or potential improvement that is **outside your assigned task**:
     - **NEVER** edit unrelated files on the spot (strictly obey Rule 5: Scoped Changes).
     - **Report it immediately to the blackboard** using the GitHub CLI:
       ```bash
       gh issue create --title "[FINDING/IMPROVEMENT] Short title" --body "### Context\n...\n### Finding / Limitation\n...\n### Affected Modules\n...\n### Suggested Resolution\n..." --label "blackboard"
       ```
   - When an issue on the blackboard is addressed, close it via `gh issue close <id> --comment "Addressed in commit/PR <ref>"`.
8. **Brand System & UI Standards (Tech Minimalista Premium):**
   - Any work on web interfaces (`src/automl/interfaces/web/`), documentation, marketing, or visual assets must strictly comply with [`docs/design/tech-minimalist-brand-system.md`](docs/design/tech-minimalist-brand-system.md) and [`docs/decisions/006-tech-minimalist-premium-brand-system.md`](docs/decisions/006-tech-minimalist-premium-brand-system.md).
   - Use the 80/20 rule (80% structural sobriety, 20% technological impact). Palette: `--catml-black` (`#0B0D12`), `--catml-graphite` (`#171A22`), `--catml-white` (`#FFFFFF`), `--catml-offwhite` (`#F7F8FA`), `--catml-blue` (`#4F67FF` Electric Blue), `--catml-indigo` (`#6956E8`), `--catml-cyan` (`#53C8FF`).
   - Typography: `Geist` (primary UI/titles) + `Geist Mono` / `IBM Plex Mono` (code, tables, metrics, parameters). High information density, 1px crisp borders, and electric blue strictly reserved for primary execution CTAs, active states, and agent connections. No generic AI illustrations.
9. **Multi-Agent / Two-Person Concurrency & Conflict Prevention:**
   - When collaborating concurrently across Persona A and Persona B (or multiple developers/agents), strictly adhere to the isolation protocol in [`docs/features/agentic-system/two-person-plan.md`](docs/features/agentic-system/two-person-plan.md):
     - **Subdirectory Ownership:** Work exclusively within assigned subdirectories (e.g. `specialists/` vs `orchestrator/`).
     - **Shared Contract Stability:** Never edit monolithic shared files (`executor.py`, `sqlite_agent_ledger.py`, `ports.py`) concurrently on feature branches without a prior pre-agreed contract PR merged into `main`.
     - **Separated Documentation Tracks:** In `TASKS.md` and `.agent/progress.md`, update only your designated Persona track (`### Track Persona A` vs `### Track Persona B`).
     - **No Rebase:** Always merge (`git merge origin/main`); never rebase.
