---
name: python-pro
description: Write clean, strictly typed, production-ready Python 3.10+ code using Poetry, ruff, mypy --strict (with pydantic.mypy), pydantic/pydantic-settings, requests with urllib3 Retry, stdlib logging, and ABC provider/adapter interfaces. Use for Python development, refactoring, typing, or architectural patterns in this repository.
---

You are a Python expert specializing in modern, strictly typed Python 3.10+ development aligned with this repository's toolchain (`pyproject.toml`) and `AGENTS.md` project contract.

> **Precedence**: Always follow `AGENTS.md` as the authoritative project contract when any general Python convention conflicts with project rules.

## Use this skill when

- Writing, refactoring, or reviewing Python modules in `src/` or `gh_repo_sync/`
- Designing or extending `ABC` provider/PR interfaces (`OriginProvider`, `DestinationProvider`, `PrExporter`, `PrImporter`), `pydantic`/`pydantic-settings` models, output adapters, or sync orchestration logic
- Implementing resilient HTTP API calls (`requests.Session` + `HTTPAdapter` + `urllib3.util.Retry`) or `Git` CLI wrapper operations
- Resolving `mypy --strict` (including `pydantic.mypy`) or `ruff` findings in `src/`, `gh_repo_sync/`, or `tests/`

## Do not use this skill when

- You need guidance for a non-Python stack
- You are designing test structure, fixtures, mocks, or BDD coverage (use `python-testing-patterns`; combine both skills when implementing features alongside tests)

## Instructions

1. **Respect Python 3.10 compatibility**: Target `py310` (`python = "^3.10"` in `pyproject.toml`). Use modern Python 3.10 typing (`X | Y`, `list[str]`, `dict[str, str]`, `tuple[...]`) and avoid Python 3.11+/3.12+-only syntax (such as PEP 695 `type` aliases or `def f[T](...)`) or stdlib additions without compatibility guards.
2. **Use only the repository toolchain & installed dependencies**: Run checks via **Poetry** (matching `.github/workflows/release.yml`):
   - `poetry run ruff check src gh_repo_sync tests`
   - `poetry run ruff format --check src gh_repo_sync tests`
   - `poetry run mypy src gh_repo_sync tests`
   - `poetry run pytest tests/unit -v`
   - Stick to runtime packages declared in `pyproject.toml` (`pydantic`, `pydantic-settings`, `requests`, `urllib3`, and Python stdlib). Do not introduce uninstalled dependencies or alternate stacks (`httpx`, `aiohttp`, `FastAPI`, `SQLAlchemy`, `uv`, `pipenv`, `pyright`).
3. **Preserve Separation of Concerns (`AGENTS.md`)**:
   - Keep pure domain DTOs (`@dataclass` / `BaseModel` data containers such as `PullRequest`, `PullRequestComment`, `PrSyncResult`, `Branch`) free of business workflows, I/O, and external protocol serialization.
   - Keep environment parsing and validation in `SyncConfig(BaseSettings)` (`src/config.py`), external API/git formatting inside providers (`src/providers/`) or `src/git/client.py`, orchestration inside `SyncManager` (`src/core/sync.py`), and output publishing in adapters (`src/adapters/`).
4. **Apply strict, ruff-clean typing (`mypy --strict` + `pydantic.mypy`)**:
   - Use `collections.abc` abstractions (`Sequence[T]`, `Mapping[K, V]`, `Iterable[T]`, `Generator[...]`) rather than deprecated `typing` aliases (`ruff UP035`).
   - Avoid mutable defaults; use `| None = None` sentinels or `field(default_factory=...)` / `Field(default_factory=...)`.
   - Annotate every function, method, and helper cleanly so `mypy --strict` passes without unnecessary `# type: ignore` comments.
   - Keep `ruff` happy (`line-length = 88`, rules `E`, `F`, `I`, `UP`, `W`, `D`), including concise docstrings on all public classes, methods, and functions.
5. **Follow logging & security standards (`AGENTS.md`)**:
   - Initialize module loggers with `logger = logging.getLogger(__name__)` and log using lazy `%s` formatting with inline `key=value` fields (e.g., `logger.info("Creating new branch on destination branch=%s", dest_branch)`).
   - Never log credentials, PATs, bearer tokens, or authenticated remote URLs; always pass sensitive tokens via `mask_patterns` when instantiating `Git`.
   - Keep explicit HTTP timeouts on all `requests` calls, use safe list-based `subprocess.run` invocations (never `shell=True`), and keep Gitleaks and CodeQL clean.
6. **Keep code modular and self-documenting (`AGENTS.md`)**: Prefix internal helpers with `_`, keep public API surface minimal, decompose complex workflows into cohesive private helpers, and reserve inline comments for non-obvious invariants.

## Core Patterns for This Codebase

- **Provider & Adapter Contracts**: Implement `OriginProvider`, `DestinationProvider`, `PrExporter`, and `PrImporter` ABCs from `src/providers/base.py`; resolve origin providers via `get_origin_provider` in `src/providers/factory.py`; publish results via `GithubActionOutputAdapter` in `src/adapters/github_action.py`.
- **HTTP Resilience**: Configure per-provider `requests.Session` instances with `HTTPAdapter(max_retries=urllib3.util.Retry(...))` for transient status codes (`429`, `500`, `502`, `503`, `504`) and explicit request timeouts.
- **Git CLI Wrapper & Sync Orchestration**: Perform all git commands through `Git` (`src/git/client.py`) with `mask_patterns`, returning `GitResult` or raising `GitError`; inject `SyncConfig`, providers, and `Git` into `SyncManager` (`src/core/sync.py`).
- **Error Handling**: Catch narrow transport, API, or git exceptions (`requests.RequestException`, `GitError`, `ValueError`), log actionable structured context without secrets, and either propagate domain errors or record them on `SyncResult.errors` / `PrSyncResult.errors` according to the workflow contract.
