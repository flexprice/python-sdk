# WorkflowRuns

## Overview

### Available Operations

* [create_workflow_run](#create_workflow_run) - Trigger workflow run
* [query_workflow_runs](#query_workflow_runs) - Query workflow runs
* [get_workflow_run](#get_workflow_run) - Get workflow run

## create_workflow_run

Use when starting a workflow, by workflow_definition_lookup_key or workflow_definition_id, with its input. The run executes the workflow's current version in the background: 202 returns it queued, and GET /workflows/runs/{id} or the workflow_run.completed and workflow_run.failed webhooks give the outcome. Sending the same idempotency_key again returns the run it created, with 200.

### Example Usage

<!-- UsageSnippet language="python" operationID="createWorkflowRun" method="post" path="/workflows/runs" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_runs.create_workflow_run(idempotency_key="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `idempotency_key`                                                   | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `input`                                                             | Dict[str, *Any*]                                                    | :heavy_minus_sign:                                                  | N/A                                                                 |
| `workflow_definition_id`                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `workflow_definition_lookup_key`                                    | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowRunResponse](../../models/workflowrunresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 404                       | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## query_workflow_runs

Use when listing or searching runs, newest first, filtered by workflow, status or creation time.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryWorkflowRuns" method="post" path="/workflows/runs/search" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_runs.query_workflow_runs()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `end_time`                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)              | :heavy_minus_sign:                                                                | N/A                                                                               |
| `expand`                                                                          | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `limit`                                                                           | *Optional[int]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `offset`                                                                          | *Optional[int]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `order`                                                                           | [Optional[models.WorkflowRunFilterOrder]](../../models/workflowrunfilterorder.md) | :heavy_minus_sign:                                                                | N/A                                                                               |
| `sort`                                                                            | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `start_time`                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)              | :heavy_minus_sign:                                                                | N/A                                                                               |
| `status`                                                                          | List[[models.WorkflowRunStatus](../../models/workflowrunstatus.md)]               | :heavy_minus_sign:                                                                | N/A                                                                               |
| `workflow_definition_id`                                                          | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `retries`                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                  | :heavy_minus_sign:                                                                | Configuration to override the default retry behavior of the client.               |

### Response

**[models.ListWorkflowRunsResponse](../../models/listworkflowrunsresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_workflow_run

Use when checking a run's outcome: its status, input, the version it executed, each step's result and, when it failed, the error with the failed step and message.

### Example Usage

<!-- UsageSnippet language="python" operationID="getWorkflowRun" method="get" path="/workflows/runs/{id}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_runs.get_workflow_run(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Workflow run ID                                                     |
| `expand`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Comma-separated fields to expand: workflow_definition               |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowRunResponse](../../models/workflowrunresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 404                       | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |