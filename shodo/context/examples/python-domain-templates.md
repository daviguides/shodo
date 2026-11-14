# Python Domain Templates

## Machine Learning Model Training

```python
def train_model(
    dataset: pd.DataFrame,
    target_column: str,
    model_config: ModelConfig,
) -> TrainedModel:
    """Train ML model with explicit validation and error handling."""
    # Explicit validation
    if dataset.empty:
        raise ValueError("Dataset cannot be empty")

    # Clear preprocessing steps
    clean_data = preprocess_dataset(dataset)
    features, target = extract_features_and_target(
        data=clean_data,
        target_column=target_column,
    )

    # Explicit model training
    model = initialize_model(config=model_config)
    trained_model = model.fit(features=features, target=target)

    return trained_model
```

## Web API Endpoint

```python
@app.post("/users/{user_id}/discount")
def calculate_user_discount(
    user_id: int,
    discount_request: DiscountRequest,
    db: Database = Depends(get_database),
) -> DiscountResponse:
    """Calculate discount for specific user."""
    # Explicit validation
    user = get_user_or_404(user_id=user_id, db=db)
    validate_discount_request(request=discount_request)

    # Clear business logic
    discount = calculate_discount(
        user=user,
        amount=discount_request.amount,
    )

    # Explicit response
    return DiscountResponse(
        user_id=user_id,
        original_amount=discount_request.amount,
        discount_amount=discount.amount,
        final_amount=discount.final_amount,
    )
```
