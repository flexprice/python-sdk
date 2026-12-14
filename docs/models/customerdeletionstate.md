# CustomerDeletionState

## Example Usage

```python
from flexprice.models import CustomerDeletionState

# Open enum: unrecognized values are captured as UnrecognizedStr
value: CustomerDeletionState = "pending_suppression"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"pending_suppression"`
- `"suppressed"`
- `"redacting"`
- `"completed"`
- `"failed"`
- `"cancelled"`
