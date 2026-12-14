# ScheduledTaskInterval

## Example Usage

```python
from flexprice.models import ScheduledTaskInterval

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ScheduledTaskInterval = "hourly"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"hourly"`
- `"daily"`
- `"weekly"`
- `"monthly"`
- `"manual"`
