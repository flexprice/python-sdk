# EventDeletionStep

## Example Usage

```python
from flexprice.models import EventDeletionStep

# Open enum: unrecognized values are captured as UnrecognizedStr
value: EventDeletionStep = "WAITING"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"WAITING"`
- `"RECORDING"`
- `"DELETING_METER_USAGE"`
- `"DELETING_EVENTS"`
- `"VERIFYING"`
- `"RECOMPUTING"`
- `"COMPLETING"`
- `"RECHECKING"`
- `"DONE"`
