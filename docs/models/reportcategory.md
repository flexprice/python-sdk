# ReportCategory

## Example Usage

```python
from flexprice.models import ReportCategory

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ReportCategory = "billing"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"billing"`
- `"receivables"`
- `"customers"`
- `"credits"`
- `"usage"`
- `"payments"`
