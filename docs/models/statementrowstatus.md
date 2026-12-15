# StatementRowStatus

## Example Usage

```python
from flexprice.models import StatementRowStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: StatementRowStatus = "new"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"new"`
- `"already_imported"`
- `"debit_ignored"`
- `"unparseable"`
