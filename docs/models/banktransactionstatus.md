# BankTransactionStatus

## Example Usage

```python
from flexprice.models import BankTransactionStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: BankTransactionStatus = "pending"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"pending"`
- `"confirmed"`
- `"ignored"`
