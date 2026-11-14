# Python Testing Tools Specification

## Overview

Specification for Python testing tools beyond the essentials: pytest project
configuration, parametrization, Hypothesis, test best practices. Coverage,
fixtures, plugins, mocking, async and timeouts: `python-testing-essentials-spec.md`.

## pytest Configuration

### Project Configuration
**Requirement**: Configure pytest in `pyproject.toml`.

**Mandatory Settings:**
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
```

## pytest Parametrization

### Basic Parametrization
**Requirement**: Use `@pytest.mark.parametrize` for scenario testing.

**Pattern:**
```python
@pytest.mark.parametrize(
    "input_value,expected",
    [
        (value1, expected1),
        (value2, expected2),
        (value3, expected3),
    ],
)
def test_function(input_value: int, expected: int) -> None:
    """Test function with multiple scenarios."""
    result = function_under_test(input_value)
    assert result == expected
```

### Complex Parametrization
**Pattern:**
```python
@pytest.mark.parametrize(
    "user_type,amount,expected_discount",
    [
        ("standard", Decimal("100"), Decimal("0")),
        ("premium", Decimal("100"), Decimal("10")),
        ("premium", Decimal("1000"), Decimal("150")),
    ],
    ids=["standard-user", "premium-small", "premium-large"],
)
def test_discount_calculation(
    user_type: str,
    amount: Decimal,
    expected_discount: Decimal,
) -> None:
    """Test discount calculation for various scenarios."""
    result = calculate_discount(user_type, amount)
    assert result == expected_discount
```

## Hypothesis (Property-Based Testing)

### Installation
**Requirement**: Include hypothesis in test dependencies.

```toml
[project.optional-dependencies]
test = [
    "pytest>=8.0.0",
    "hypothesis>=6.90.0",
    "pytest-cov>=4.1.0",
]
```

### Basic Property Test
**Pattern:**
```python
from hypothesis import given
from hypothesis import strategies as st

@given(st.integers())
def test_function_with_any_integer(value: int) -> None:
    """Test function handles any integer correctly."""
    result = function_under_test(value)
    # Assert properties that must always hold
    assert isinstance(result, int)
```

### Common Strategies
**Requirement**: Use appropriate hypothesis strategies.

**Built-in Strategies:**
- `st.integers()` - Integer values
- `st.floats()` - Float values
- `st.text()` - Unicode text
- `st.booleans()` - Boolean values
- `st.lists()` - Lists of values
- `st.dictionaries()` - Dictionaries
- `st.tuples()` - Tuples
- `st.emails()` - Email addresses
- `st.uuids()` - UUID values

**Composite Strategies:**
```python
from hypothesis import strategies as st

# Custom strategy for user data
user_strategy = st.fixed_dictionaries({
    "id": st.integers(min_value=1),
    "email": st.emails(),
    "name": st.text(min_size=1, max_size=100),
    "is_active": st.booleans(),
})

@given(user_strategy)
def test_user_validation(user: dict[str, object]) -> None:
    """Test user validation with generated data."""
    result = validate_user(user)
    assert result.is_valid or result.errors
```

### Hypothesis Configuration
**Requirement**: Configure hypothesis for project needs.

**Configuration:**
```python
from hypothesis import settings, HealthCheck

# In conftest.py or test file
settings.register_profile(
    "ci",
    max_examples=1000,
    deadline=None,
    suppress_health_check=[HealthCheck.too_slow],
)

settings.register_profile("dev", max_examples=100)
settings.load_profile("dev")  # or "ci" in CI environment
```

## Best Practices

### Test Data
- Use fixtures for shared data
- Keep test data minimal
- Avoid hardcoded values
- Use factories for complex data

### Assertions
- One logical assertion per test
- Use specific assertions (`assert x == y`, not `assert x`)
- Include failure messages when helpful
- Validate side effects explicitly

### Test Maintenance
- Keep tests DRY (Don't Repeat Yourself)
- Refactor tests like production code
- Update tests with code changes
- Remove obsolete tests
