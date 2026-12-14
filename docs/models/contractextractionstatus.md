# ContractExtractionStatus

## Example Usage

```python
from flexprice.models import ContractExtractionStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ContractExtractionStatus = "pending"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"pending"`
- `"processing"`
- `"completed"`
- `"failed"`
