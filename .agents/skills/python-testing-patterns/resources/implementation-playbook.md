# Python Testing Patterns Implementation Playbook

Detailed `pytest` patterns, fixtures, mocking techniques, and code examples aligned with `AGENTS.md` and `pyproject.toml`.

> **Project Alignment (`AGENTS.md` & `pyproject.toml`)**:
> - Target Python `^3.10` (`py310`).
> - All test files must pass `mypy --strict` (annotate every test function with `-> None`, type fixture parameters and helper stubs) and `ruff` (`collections.abc.Generator`, `X | Y` unions).
> - Exercise only public APIs, skip pure data-only DTOs without custom logic or computed `@property` methods, assert all relevant attributes of returned objects, and name every test `test_given_<precondition>_when_<action>_then_<outcome>`.
> - Use only installed tools (`pytest`, `pytest-mock`, `responses`, stdlib `unittest.mock`).

---

## Core Concepts

### 1. Test Suites in This Repository
- **Unit Tests (`tests/unit/`)**: Fast, deterministic, completely offline tests validating behavioral classes and functions through public APIs with mocked HTTP (`responses`) and mocked or injected collaborators (`pytest-mock`, `unittest.mock`).
- **Integration Tests (`tests/integration/`)**: End-to-end synchronization and provider protocol tests using local bare git repositories and Dockerized HTTP emulators (`tests/integration/emulators/github_emulator.py`, `bitbucket_cloud_emulator.py`) orchestrated via `tests/integration/conftest.py`. Avoid parallel execution when tests share container state.

### 2. Test Structure (AAA Pattern)
- **Arrange**: Set up typed fixtures, `responses` stubs, mocks, and preconditions.
- **Act**: Invoke a single public method or function under test.
- **Assert**: Verify all relevant return attributes, state transitions, or raised exceptions.

### 3. Four Mandatory Behavioral Scenarios (`AGENTS.md`)
Every behavioral class should cover:
1. **Successful collaboration** (valid input + valid dependency outputs)
2. **Internal behavior & state** (transformations, calculations, state mutations)
3. **Dependency failure handling** (HTTP 4xx/5xx, timeouts, `GitError`, failing provider calls)
4. **Invalid input handling** (`ValueError`, `TypeError`, Pydantic `ValidationError`, empty/missing/malformed inputs)

---

## Fundamental Patterns

### Pattern 1: Class-Based Unit Tests & Thorough Assertions

Mirror implementation classes with `class Test<ClassName>:` and validate all relevant fields on returned domain objects.

```python
import pytest

from src.config import SyncConfig
from src.providers.azure_devops import AzureDevOpsProvider
from src.providers.factory import get_origin_provider


class TestOriginProviderFactory:
    def test_given_azure_devops_url_when_resolving_provider_then_returns_ado_provider(
        self,
    ) -> None:
        config = SyncConfig(
            ORIGIN_URL="https://dev.azure.com/acme/core/_git/payments-api",
            ORIGIN_TOKEN="pat-secret",
            DESTINATION_URL="https://github.com/acme/payments-api",
            DESTINATION_TOKEN="gh-secret",
        )

        provider = get_origin_provider(config=config)

        assert isinstance(provider, AzureDevOpsProvider)
        assert provider.get_repo_name() == "payments-api"

    def test_given_unsupported_origin_provider_when_resolving_then_raises_value_error(
        self,
    ) -> None:
        config = SyncConfig(
            ORIGIN_URL="https://example.com/acme/payments-api",
            ORIGIN_TOKEN="pat-secret",
            ORIGIN_PROVIDER="unknown-vcs",
            DESTINATION_URL="https://github.com/acme/payments-api",
            DESTINATION_TOKEN="gh-secret",
        )

        with pytest.raises(ValueError, match="Unsupported origin provider"):
            get_origin_provider(config=config)
```

### Pattern 2: Fixtures for Setup and Teardown

Use `collections.abc.Generator` (required by `ruff UP035`) and explicit type annotations on fixture definitions and consumers.

```python
from collections.abc import Generator

import pytest

from src.config import SyncConfig
from src.providers.base import PullRequest


@pytest.fixture
def sample_sync_config() -> SyncConfig:
    return SyncConfig(
        ORIGIN_URL="https://dev.azure.com/acme/core/_git/payments-api",
        ORIGIN_TOKEN="origin-token",
        DESTINATION_URL="https://github.com/acme/payments-api",
        DESTINATION_TOKEN="dest-token",
    )


@pytest.fixture
def sample_pull_request() -> PullRequest:
    return PullRequest(
        id="42",
        title="Add retry support",
        description="Adds HTTP retry strategy",
        source_branch="feature/retry",
        target_branch="main",
        author="Jane Doe",
    )


@pytest.fixture
def managed_state() -> Generator[dict[str, bool], None, None]:
    state = {"active": True}
    yield state
    state["active"] = False


def test_given_managed_state_when_running_then_reports_active(
    managed_state: dict[str, bool],
) -> None:
    assert managed_state["active"] is True
```

### Pattern 3: Parameterized Tests

Use `@pytest.mark.parametrize` and `pytest.param(..., id=...)` with full type annotations on the test parameters.

```python
import pytest

from src.providers.base import validate_branch_name


@pytest.mark.parametrize(
    ("branch", "expected"),
    [
        pytest.param("main", True, id="simple-main"),
        pytest.param("feature/ABC-123", True, id="nested-feature"),
        pytest.param("releases/v1.0.0", True, id="semver-release"),
        pytest.param("", False, id="empty-name"),
        pytest.param("-starts-with-dash", False, id="leading-dash"),
        pytest.param("has..dotdot", False, id="double-dot"),
        pytest.param("ends-with-slash/", False, id="trailing-slash"),
    ],
)
def test_given_branch_name_when_validating_then_returns_expected_result(
    branch: str,
    expected: bool,
) -> None:
    assert validate_branch_name(branch) is expected
```

### Pattern 4: Mocking `requests` HTTP Calls with `responses`

Providers use `requests.Session` mounted with `HTTPAdapter(max_retries=Retry(...))`. Mock HTTP endpoints cleanly with `@responses.activate`.

```python
import responses

from src.providers.azure_devops import AzureDevOpsProvider


class TestAzureDevOpsProvider:
    @responses.activate
    def test_given_disabled_ado_repo_response_when_checking_disabled_then_returns_true(
        self,
    ) -> None:
        provider = AzureDevOpsProvider(
            repo_url="https://dev.azure.com/my-org/my-project/_git/my-repo",
            pat="my-pat-secret",
        )
        api_url = (
            "https://dev.azure.com/my-org/my-project/"
            "_apis/git/repositories/my-repo?api-version=7.1"
        )
        responses.add(
            responses.GET,
            api_url,
            json={"id": "123", "name": "my-repo", "isDisabled": True},
            status=200,
        )

        assert provider.is_repo_disabled() is True

    @responses.activate
    def test_given_ado_http_500_when_checking_disabled_then_handles_failure_gracefully(
        self,
    ) -> None:
        provider = AzureDevOpsProvider(
            repo_url="https://dev.azure.com/my-org/my-project/_git/my-repo",
            pat="my-pat-secret",
        )
        api_url = (
            "https://dev.azure.com/my-org/my-project/"
            "_apis/git/repositories/my-repo?api-version=7.1"
        )
        responses.add(responses.GET, api_url, status=500)

        assert provider.is_repo_disabled() is False
```

### Pattern 5: Mocking `Git` and Providers with `pytest-mock` / `unittest.mock`

Inject mocked collaborators (`Git`, `OriginProvider`, `DestinationProvider`) via constructors using `MockerFixture` (`pytest-mock`) or `unittest.mock.MagicMock`.

```python
from pytest_mock import MockerFixture

from src.config import SyncConfig
from src.core.sync import SyncManager
from src.git.client import Git
from src.providers.base import DestinationProvider, OriginProvider


def test_given_disabled_origin_repo_when_executing_sync_then_marks_already_disabled(
    mocker: MockerFixture,
) -> None:
    config = SyncConfig(
        ORIGIN_URL="https://dev.azure.com/acme/core/_git/app",
        ORIGIN_TOKEN="origin-token",
        DESTINATION_URL="https://github.com/acme/app",
        DESTINATION_TOKEN="dest-token",
    )
    origin_provider = mocker.MagicMock(spec=OriginProvider)
    origin_provider.is_repo_disabled.return_value = True

    destination_provider = mocker.MagicMock(spec=DestinationProvider)
    destination_provider.get_repo_name.return_value = "app"

    git_client = mocker.MagicMock(spec=Git)
    manager = SyncManager(
        config=config,
        origin_provider=origin_provider,
        destination_provider=destination_provider,
        git_client=git_client,
    )

    result = manager.execute()

    assert result.already_disabled is True
    assert result.repo_name == "app"
    assert result.evaluated_branches == []
    assert result.errors == []
```

### Pattern 6: Testing Exceptions

Verify both the exception type and meaningful error context.

```python
import pytest
from pydantic import ValidationError

from src.config import SyncConfig
from src.git.client import GitError, GitResult


def test_given_failed_git_result_when_raising_for_status_then_raises_git_error() -> None:
    result = GitResult(
        exit_code=128,
        stdout="",
        stderr="fatal: not a git repository",
        command=["git", "status"],
    )

    with pytest.raises(GitError, match="not a git repository") as exc_info:
        result.raise_for_status()

    assert exc_info.value.result is result


def test_given_malformed_pr_user_mapping_json_when_loading_config_then_raises_validation_error() -> None:
    with pytest.raises(ValidationError, match="Invalid JSON in PR_USER_MAPPING"):
        SyncConfig(
            ORIGIN_URL="https://dev.azure.com/acme/core/_git/app",
            ORIGIN_TOKEN="origin-token",
            DESTINATION_URL="https://github.com/acme/app",
            DESTINATION_TOKEN="dest-token",
            PR_USER_MAPPING="{invalid-json",
        )
```

### Pattern 7: Environment Isolation with `monkeypatch`

Use `pytest.MonkeyPatch` to isolate environment variables when testing `SyncConfig` or `main()`.

```python
import pytest

from src.config import SyncConfig


def test_given_branch_mapping_env_var_when_loading_config_then_parses_mapping(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    monkeypatch.setenv("ORIGIN_URL", "https://dev.azure.com/acme/core/_git/app")
    monkeypatch.setenv("ORIGIN_TOKEN", "origin-token")
    monkeypatch.setenv("DESTINATION_URL", "https://github.com/acme/app")
    monkeypatch.setenv("DESTINATION_TOKEN", "dest-token")
    monkeypatch.setenv("BRANCH_MAPPING", "master:main,dev:develop")

    config = SyncConfig()

    assert config.branch_mapping == {"master": "main", "dev": "develop"}
    assert config.reverse_branch_mapping == {"main": "master", "develop": "dev"}
```

### Pattern 8: Temporary Files and Directories with `tmp_path`

Use `pathlib.Path` via `pytest`'s built-in `tmp_path` fixture for file-based tests (e.g., `SyncResult.write_to_file`, temporary git workspaces).

```python
import json
from pathlib import Path

from src.config import SyncResult


def test_given_sync_result_when_writing_to_file_then_serializes_valid_json(
    tmp_path: Path,
) -> None:
    output_file = tmp_path / "nested" / "sync.json"
    result = SyncResult(
        repo_name="app",
        origin_repo="https://dev.azure.com/acme/core/_git/app",
        destination_repo="https://github.com/acme/app",
        updated_branches=["main"],
    )

    result.write_to_file(str(output_file))

    assert output_file.exists()
    payload = json.loads(output_file.read_text(encoding="utf-8"))
    assert payload["repo_name"] == "app"
    assert payload["updated_branches"] == ["main"]
```

---

## Testing Best Practices

### Test Organization (Actual Repository Layout)

```text
tests/
├── unit/                                 # Fast, offline unit tests (public APIs only)
│   ├── test_azure_devops_provider.py
│   ├── test_bitbucket_cloud_provider.py
│   ├── test_config.py
│   ├── test_git_client.py
│   ├── test_github_action_adapter.py
│   ├── test_main.py
│   ├── test_provider_factory.py
│   ├── test_release_notes.py
│   ├── test_sync.py
│   ├── test_unit_github_provider.py
│   └── test_version.py
└── integration/                          # Local git & Dockerized emulator tests
    ├── conftest.py                       # Docker container fixtures for emulators
    ├── docker-compose.yml
    ├── Dockerfile.test
    ├── emulators/
    │   ├── bitbucket_cloud_emulator.py
    │   └── github_emulator.py
    ├── test_github_provider.py
    └── test_integration_sync.py
```

### Running Tests & Quality Gates via Poetry

```bash
# Run fast offline unit suite
poetry run pytest tests/unit -v

# Run a single test file or class
poetry run pytest tests/unit/test_sync.py -k TestSyncManager

# Run integration tests (requires Docker for containerized emulators)
poetry run pytest tests/integration -v

# Run full CI static analysis gate
poetry run ruff check src gh_repo_sync tests
poetry run ruff format --check src gh_repo_sync tests
poetry run mypy src gh_repo_sync tests
```

---

## Best Practices Summary

1. **Write tests alongside code** and cover all 4 mandatory behavioral scenarios (`AGENTS.md`).
2. **Test one behavior/scenario per test** and assert all relevant attributes of returned objects.
3. **Use BDD-style test names** (`test_given_<precondition>_when_<action>_then_<outcome>`).
4. **Mirror implementation classes** (`class Test<ClassName>:`) when testing class-based modules.
5. **Keep tests strictly typed** (`-> None`, typed fixtures/mocks, `mypy --strict` clean).
6. **Keep unit tests offline and isolated** via `responses`, `pytest-mock`, or `unittest.mock`.
7. **Use `tmp_path` and `monkeypatch`** instead of mutating real files or process environment state.
8. **Parametrize repetitive edge cases** with `@pytest.mark.parametrize`.
9. **Run integration tests serially** when sharing Dockerized emulator containers.
10. **Verify with Poetry** (`ruff`, `mypy`, `pytest`) before completing changes.
