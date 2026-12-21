# Agent Instructions & Project Contract

This document defines the authoritative architectural, testing, and operational rules for `gh-repo-sync`.

## Specialized Skills

Implementation details for Python tooling and test authoring live in specialized skills under `.agents/skills/`:
- **`python-pro`** (`.agents/skills/python-pro/SKILL.md`): Python 3.10+ typing, `ruff`, `mypy --strict`, Poetry commands, `requests` retry patterns, and `src/` codebase idioms.
- **`python-testing-patterns`** (`.agents/skills/python-testing-patterns/SKILL.md`): `pytest` structure, fixtures, `responses`, `pytest-mock`, `unittest.mock`, and strictly typed test examples.

When any general convention conflicts with this file, `AGENTS.md` takes precedence.

## 1. Encapsulation, API Design & Documentation

- **Public vs. Private Differentiation**: Strictly separate public interfaces from private implementation details across all modules, classes, and helpers.
- **Private Members**: Prefix all internal helper methods, utility functions, and non-exported routines with a single underscore (`_`).
- **Minimal Surface Area**: Expose the minimum number of public classes, methods, and functions needed to fulfill a module's contract.
- **Public API Docstrings**: All public classes, methods, and functions must have clear, concise docstrings describing purpose, parameters, return values, and notable exceptions. Internal helpers do not require docstrings if self-explanatory.
- **Minimal Inline Comments**: Prefer self-documenting code; add inline comments only for non-obvious invariants or complex logic that cannot be understood from the code alone.

## 2. Data Containers & Separation of Concerns

- **Pure Domain DTOs**: Data transfer objects and models that represent domain state (e.g., `@dataclass` and `BaseModel` containers such as `PullRequest`, `PullRequestComment`, `PrSyncResult`, `Branch`) must hold data only—no external I/O, business workflows, or provider-specific serialization logic.
- **Configuration Models**: Settings models (`SyncConfig(BaseSettings)` in `src/config.py`) may handle environment variable parsing, validation, and derived configuration properties.
- **Provider, Git & Adapter Encapsulation**: External API formatting, retry/HTTP transport logic, git CLI invocations, and output formatting belong inside providers (`src/providers/`), `src/git/client.py`, `src/core/sync.py`, or adapters (`src/adapters/`).

## 3. Testing Contract

### Unit Tests (`tests/unit/`)

- **Scope & Isolation**: Unit tests must be fast, deterministic, and completely offline. Mock or inject all HTTP, git subprocess, and external dependencies.
- **Behavior Coverage (Exclude Pure DTOs)**: Cover every class and function that encapsulates behavior, workflows, validation, or transformations. Do not unit-test pure data-only DTOs unless they define custom validation, state transitions, or computed `@property` logic.
- **Public API Only**: Exercise behavior exclusively through public methods and functions. Never invoke or inspect private (`_method`) helpers directly in unit tests.
- **Required Scenarios**: A unit test suite for any behavioral class must cover:
  1. *Successful Collaboration*: Valid inputs with valid collaborator outputs produce the expected result.
  2. *Internal Behavior & State*: Valid inputs verify business logic, transformations, and state transitions.
  3. *Dependency Failure Handling*: Failing dependencies (HTTP 4xx/5xx, timeouts, `GitError`, provider errors) are handled, translated, logged, or propagated properly.
  4. *Invalid Input Handling*: Missing, empty, or malformed inputs raise the expected validation or domain errors (`ValueError`, `TypeError`, `ValidationError`).
- **BDD Naming Pattern**: Name all new and updated tests using `test_given_<precondition>_when_<action>_then_<outcome>`.
  - *Examples*:
    - `test_given_disabled_origin_repo_when_executing_sync_then_marks_already_disabled`
    - `test_given_branch_mapping_when_syncing_branches_then_pushes_to_mapped_destination`
    - `test_given_ado_http_500_when_checking_disabled_then_returns_false`
    - `test_given_unsupported_origin_provider_when_resolving_provider_then_raises_value_error`

### Integration Tests (`tests/integration/`)

- **Scope & Validation**: Validate end-to-end sync flows and provider protocol compliance using local bare git repositories and Dockerized HTTP emulators (`tests/integration/emulators/`).
- **Execution & Isolation**: Run serially when tests share Docker containers or repository state to avoid cross-test interference.

*(For pytest fixtures, `responses`, `pytest-mock`, and `mypy --strict` test patterns, use the `python-testing-patterns` skill.)*

## 4. Logging & Security Standards

- **Default Level**: Application-wide default log level is `INFO`, configurable via the `LOG_LEVEL` environment variable in `src/main.py`.
- **Logger Initialization**: Use Python's standard library `logging` with a module-level logger:
  ```python
  import logging

  logger = logging.getLogger(__name__)
  ```
- **Lazy Formatting**: Pass dynamic context via `%s` placeholders with inline `key=value` fields (e.g., `logger.info("Creating new branch on destination branch=%s", dest_branch)`) rather than f-strings or eager `%` formatting.
- **Configuration Ownership**: Call `logging.basicConfig(...)` strictly inside the CLI entrypoint (`src/main.py`) so embedding applications retain control over log level, handlers, and formatting.
- **Level Criteria**:
  - `DEBUG`: Fine-grained diagnostic traces (git commands executed, exclusive-path restoration/purging details, already-synced branches, unparseable URL fallbacks).
  - `INFO`: Coarse-grained lifecycle milestones and summary metrics (sync step transitions, discovered branches, branch creation/updates/pruning, PR sync milestones, final sync completion).
  - `WARNING`: Recoverable or skipped conditions (disabled origin repo, unsupported PR sync configuration, invalid mapped branch names, non-fatal branch deletion failures).
  - `ERROR`: Unrecoverable operational failures (configuration validation errors, failed git pushes, failed tag pushes, unhandled sync failures).
- **Zero Secret Leakage**: Never log PATs, bearer tokens, passwords, authorization headers, or authenticated remote URLs. Always pass secret values through `mask_patterns` when instantiating `Git`.
- **Domain Separation**: Keep pure DTOs and abstract interfaces free of logging statements; log inside orchestrators, providers, git clients, adapters, and CLI entrypoints.
