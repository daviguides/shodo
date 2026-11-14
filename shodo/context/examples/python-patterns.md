# Python Patterns and Best Practices

## Naming Patterns

### Functions (Verb-based)
```python
# ✅ EXPLICIT PATTERNS
def calculate_user_discount(user: User, amount: Decimal) -> Decimal: ...
def validate_email_format(email: str) -> bool: ...
def convert_celsius_to_fahrenheit(celsius: float) -> float: ...
def fetch_user_from_database(user_id: int, db: Database) -> User: ...
def transform_raw_data_to_model(data: dict) -> Model: ...
```

### Classes (Noun-based)
```python
# ✅ EXPLICIT PATTERNS
class EmailValidator: ...
class UserDiscountCalculator: ...
class PaymentProcessor: ...
class DataTransformer: ...
class ConfigurationManager: ...
```

### Booleans (Question-form)
```python
# ✅ CLEAR BOOLEAN INTENT
is_user_active: bool = True
has_valid_subscription: bool = False
can_process_payment: bool = True
should_send_notification: bool = False
```

## Validation Pattern

### Input Validation First
```python
def process_payment(amount: Decimal, currency: str) -> PaymentResult:
    """Process payment with upfront validation."""
    # Validate all inputs FIRST
    if amount <= 0:
        raise ValueError("Amount must be positive")

    if not currency:
        raise ValueError("Currency must be specified")

    if currency not in SUPPORTED_CURRENCIES:
        raise ValueError(f"Unsupported currency: {currency}")

    # Main logic after validation
    return _execute_payment(amount=amount, currency=currency)
```

## Orchestration Pattern

### Main Function as Orchestrator
```python
def calculate_discount(
    user: User,
    purchase_amount: Decimal,
) -> DiscountResult:
    """Main function orchestrates workflow."""
    # Main function coordinates steps
    _validate_inputs(user=user, purchase_amount=purchase_amount)

    loyalty_discount = _calculate_loyalty_discount(user=user)
    volume_discount = _calculate_volume_discount(amount=purchase_amount)

    total_discount = _combine_discounts(
        loyalty=loyalty_discount,
        volume=volume_discount,
    )

    return _create_result(
        original_amount=purchase_amount,
        discount=total_discount,
    )


def _validate_inputs(user: User, purchase_amount: Decimal) -> None:
    """Helper: Validate inputs."""
    ...


def _calculate_loyalty_discount(user: User) -> Decimal:
    """Helper: Calculate loyalty-based discount."""
    ...


def _calculate_volume_discount(amount: Decimal) -> Decimal:
    """Helper: Calculate volume-based discount."""
    ...
```

## Error Handling Patterns

### Specific Exceptions
```python
# Define specific exception types
class PaymentError(Exception):
    """Base exception for payment operations."""
    pass


class PaymentValidationError(PaymentError):
    """Raised when payment validation fails."""
    pass


class PaymentProcessingError(PaymentError):
    """Raised when payment processing fails."""
    pass


# Use in functions
def process_payment(data: PaymentData) -> PaymentResult:
    """Process payment with specific exceptions."""
    if not data.is_valid():
        raise PaymentValidationError(
            f"Invalid payment data: {data.validation_errors}"
        )

    try:
        result = charge_card(data)
    except NetworkError as e:
        raise PaymentProcessingError(
            "Payment service unavailable"
        ) from e

    return result
```
