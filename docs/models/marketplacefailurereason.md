# MarketplaceFailureReason

## Example Usage

```python
from flexprice.models import MarketplaceFailureReason

# Open enum: unrecognized values are captured as UnrecognizedStr
value: MarketplaceFailureReason = "auth_failed"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"auth_failed"`
- `"connection_unavailable"`
- `"missing_mapping"`
- `"invalid_quantity"`
- `"provider_error"`
- `"flush_failed"`
