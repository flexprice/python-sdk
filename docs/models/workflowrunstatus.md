# WorkflowRunStatus

## Example Usage

```python
from flexprice.models import WorkflowRunStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: WorkflowRunStatus = "queued"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"queued"`
- `"running"`
- `"completed"`
- `"failed"`
