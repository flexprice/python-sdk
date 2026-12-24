# WorkflowActions

## Overview

### Available Operations

* [list_workflow_actions](#list_workflow_actions) - List workflow actions
* [query_workflow_actions](#query_workflow_actions) - Query workflow actions
* [get_workflow_action](#get_workflow_action) - Get workflow action

## list_workflow_actions

Use when building the workflow editor palette: the actions a workflow can use, with their kind and category.

### Example Usage

<!-- UsageSnippet language="python" operationID="listWorkflowActions" method="get" path="/workflows/actions" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_actions.list_workflow_actions()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `categories`                                                                            | List[[models.Category](../../models/category.md)]                                       | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `expand`                                                                                | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `limit`                                                                                 | *Optional[int]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `names`                                                                                 | List[*str*]                                                                             | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `offset`                                                                                | *Optional[int]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `order`                                                                                 | [Optional[models.ListWorkflowActionsOrder]](../../models/listworkflowactionsorder.md)   | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `sort`                                                                                  | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `status`                                                                                | [Optional[models.ListWorkflowActionsStatus]](../../models/listworkflowactionsstatus.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `retries`                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                        | :heavy_minus_sign:                                                                      | Configuration to override the default retry behavior of the client.                     |

### Response

**[models.ListWorkflowActionsResponse](../../models/listworkflowactionsresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## query_workflow_actions

Use when searching the action palette with filters in the request body, for example by category.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryWorkflowActions" method="post" path="/workflows/actions/search" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_actions.query_workflow_actions()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `categories`                                                                            | List[[models.WorkflowActionCategory](../../models/workflowactioncategory.md)]           | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `expand`                                                                                | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `limit`                                                                                 | *Optional[int]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `names`                                                                                 | List[*str*]                                                                             | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `offset`                                                                                | *Optional[int]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `order`                                                                                 | [Optional[models.WorkflowActionFilterOrder]](../../models/workflowactionfilterorder.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `sort`                                                                                  | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `status`                                                                                | [Optional[models.Status]](../../models/status.md)                                       | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `retries`                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                        | :heavy_minus_sign:                                                                      | Configuration to override the default retry behavior of the client.                     |

### Response

**[models.ListWorkflowActionsResponse](../../models/listworkflowactionsresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_workflow_action

Use when rendering a step's form: the action's input and output JSON Schemas. x-entity marks a field filled from an entity list and x-format currency marks a currency field.

### Example Usage

<!-- UsageSnippet language="python" operationID="getWorkflowAction" method="get" path="/workflows/actions/{name}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow_actions.get_workflow_action(name="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `name`                                                              | *str*                                                               | :heavy_check_mark:                                                  | Action name                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowActionSchemaResponse](../../models/workflowactionschemaresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 404                       | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |