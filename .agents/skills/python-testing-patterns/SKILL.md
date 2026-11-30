---
name: python-testing-patterns
description: Implement comprehensive, strictly typed Python tests with pytest, fixtures, pytest-mock, responses, unittest.mock, and BDD-style Given-When-Then naming aligned with AGENTS.md. Use when writing unit or integration tests, setting up test fixtures, or debugging failing tests.
---

# Python Testing Patterns

Comprehensive guide to implementing robust testing strategies in Python using `pytest`, fixtures, `pytest-mock` (`MockerFixture`), `responses`, `unittest.mock`, parameterization, and BDD-style naming aligned with `AGENTS.md`.

> **Precedence**: Always follow `AGENTS.md` as the authoritative testing contract. Combine with `python-pro` for `src/` changes and `mypy --strict`/`ruff` rules.

## Use this skill when

- Writing unit tests in `tests/unit/` or integration tests in `tests/integration/`
- Designing `pytest` fixtures, parameterization, `responses` HTTP mocks, or `pytest-mock` / `unittest.mock` collaborator mocks
- Implementing test-driven development (TDD) or adding regression tests for bug fixes
- Debugging failing tests or improving behavioral coverage

## Do not use this skill when

- The task is unrelated to Python testing
- You are asked to unit-test pure data-only DTOs without custom validation, state transitions, or computed `@property` logic (excluded by `AGENTS.md`)
- You are only modifying production code in `src/` (use `python-pro`)

## Instructions

1. **Follow the `AGENTS.md` testing contract**:
   - Name every new or updated test strictly as `test_given_<precondition>_when_<action>_then_<outcome>`.
   - Exercise only public APIs (never invoke or inspect `_private` methods).
   - Cover all 4 mandatory behavioral scenarios for every behavioral class: successful collaboration, internal behavior & state mutations, dependency failure handling, and invalid input handling.
2. **Place tests in the right suite**:
   - `tests/unit/`: Fast, deterministic, completely offline tests (`tests/unit/test_<module>.py`) with all HTTP, git subprocess, and external dependencies mocked or injected.
   - `tests/integration/`: End-to-end sync and provider tests using local bare git repositories and Dockerized HTTP emulators (`tests/integration/emulators/github_emulator.py`, `bitbucket_cloud_emulator.py`) managed by `tests/integration/conftest.py`. Avoid parallel execution when tests share containers or external state.
3. **Mirror implementation structure with test classes**: Split unit tests by class (`class Test<ClassName>:`) when testing class-based implementations (one test class per behavioral class; keep standalone module-level functions for function-only modules or group related helpers under a descriptive `Test<Feature>` class).
4. **Assert returned data structures thoroughly**: Validate all relevant attribute values of returned objects (such as `SyncResult`, `PrSyncResult`, `Branch`, `PullRequest`, `GitResult`) rather than stopping at a single assertion.
5. **Keep tests strictly typed (`mypy --strict`)**: Annotate every test function with `-> None`, type fixture parameters (e.g., `mocker: MockerFixture`, `monkeypatch: pytest.MonkeyPatch`, `tmp_path: Path`) and fixture return values (`collections.abc.Generator`), and type helper stubs cleanly.
6. **Use only installed testing & mocking tools**:
   - Use `pytest`, `pytest-mock` (`MockerFixture`), `responses` (`@responses.activate` for `requests` HTTP mocking), and stdlib `unittest.mock` (`Mock`, `MagicMock`, `patch`).
   - Do not introduce uninstalled libraries (`hypothesis`, `pytest-asyncio`, `pytest-cov`, `respx`, `SQLAlchemy`).
7. **Run tests & quality gates via Poetry** (matching `.github/workflows/release.yml`):
   - `poetry run pytest tests/unit -v`
   - `poetry run pytest tests/integration -v`
   - `poetry run ruff check src gh_repo_sync tests && poetry run mypy src gh_repo_sync tests`
8. **Open detailed examples when needed**: Refer to `resources/implementation-playbook.md` for `mypy --strict`-compliant `pytest` patterns (fixtures, parameterization, `responses`, `pytest-mock`, `unittest.mock`, `monkeypatch`, `tmp_path`).

## Resources

- `resources/implementation-playbook.md` for detailed, repo-aligned `pytest` patterns and code examples.
