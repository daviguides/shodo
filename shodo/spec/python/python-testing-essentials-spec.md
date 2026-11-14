# Python Testing Essentials Specification

## Overview

Testing tools every Python test author uses: coverage measurement,
fixtures, plugins, mocking, async tests, timeouts. Parametrization,
Hypothesis strategies and pytest project configuration:
`python-testing-tools-spec.md`.

## Coverage

Measure coverage at GREEN: `pytest --cov=<pkg> --cov-branch --cov-report=term-missing`. Coverage is informational, never a threshold: an owner's coverage policy (`owners.yaml`) is enforced by the runner, not by this skill.

## pytest Fixtures

### Fixture Scopes
**Requirement**: Use appropriate fixture scopes.

**Scopes:**
- `function` - Default, run once per test function
- `class` - Run once per test class
- `module` - Run once per test module
- `package` - Run once per test package
- `session` - Run once per test session

### Fixture Best Practices
**Requirement**: Follow fixture best practices.

**Rules:**
- Use `conftest.py` for shared fixtures
- Keep fixtures simple and focused
- Avoid fixture interdependencies
- Document fixture purpose clearly
- Use autouse sparingly

**Example:**
```python
# conftest.py
import pytest
from decimal import Decimal

@pytest.fixture
def sample_user() -> dict[str, object]:
    """Provide sample user for testing."""
    return {
        "id": 1,
        "email": "test@example.com",
        "name": "Test User"
    }

@pytest.fixture
def sample_amount() -> Decimal:
    """Provide sample monetary amount."""
    return Decimal("100.00")
```

## pytest Plugins

### Recommended Plugins
**Requirement**: Use appropriate pytest plugins.

**Essential:**
- `pytest-cov` - Coverage integration
- `pytest-mock` - Mocking support
- `pytest-asyncio` - Async test support

**Recommended:**
- `pytest-timeout` - Test timeout enforcement
- `pytest-benchmark` - Performance benchmarking

**Installation:**
```toml
[project.optional-dependencies]
test = [
    "pytest>=8.0.0",
    "pytest-cov>=4.1.0",
    "pytest-mock>=3.12.0",
    "pytest-asyncio>=0.21.0",
    "hypothesis>=6.90.0",
]
```

## Mocking and Patching

### unittest.mock
**Requirement**: Use `unittest.mock` for mocking.

**Pattern:**
```python
from unittest.mock import Mock, patch

def test_function_with_mock() -> None:
    """Test function with mocked dependency."""
    # Create mock
    mock_service = Mock()
    mock_service.fetch_data.return_value = {"key": "value"}

    # Use mock
    result = function_under_test(service=mock_service)

    # Verify mock calls
    mock_service.fetch_data.assert_called_once()
    assert result == expected_result
```

### pytest-mock
**Requirement**: Use pytest-mock for simpler mocking.

**Pattern:**
```python
from pytest_mock import MockerFixture


def test_function_with_mocker(mocker: MockerFixture) -> None:
    """Test function using pytest-mock."""
    # Create mock
    mock_service = mocker.patch("module.service")
    mock_service.fetch_data.return_value = {"key": "value"}

    # Use and verify
    result = function_under_test()
    mock_service.fetch_data.assert_called_once()
```

## Async Testing

### pytest-asyncio
**Requirement**: Use pytest-asyncio for async tests.

**Configuration:**
```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

**Pattern:**
```python
import pytest

@pytest.mark.asyncio
async def test_async_function() -> None:
    """Test async function."""
    result = await async_function_under_test()
    assert result == expected_value
```

## Test Performance

### Test Timeouts
**Requirement**: Set timeouts for long-running tests.

**Pattern:**
```python
@pytest.mark.timeout(5)  # 5 second timeout
def test_with_timeout() -> None:
    """Test with timeout."""
    result = function_under_test()
    assert result == expected_value
```
