# Workflow

## Overview

### Available Operations

* [create_workflow_definition](#create_workflow_definition) - Create workflow definition
* [get_workflow_definition_by_lookup_key](#get_workflow_definition_by_lookup_key) - Get workflow definition by lookup key
* [query_workflow_definitions](#query_workflow_definitions) - Query workflow definitions
* [get_workflow_definition](#get_workflow_definition) - Get workflow definition
* [update_workflow_definition](#update_workflow_definition) - Update workflow definition
* [delete_workflow_definition](#delete_workflow_definition) - Delete workflow definition
* [get_workflow_definition_version](#get_workflow_definition_version) - Get workflow definition version

## create_workflow_definition

Use when saving a new workflow: a named sequence of actions, such as finding or creating a customer and changing its plan, that later runs through POST /workflows/runs. The definition is validated step by step and saved as version 1. A 400 lists every invalid field in details.errors.

### Example Usage

<!-- UsageSnippet language="python" operationID="createWorkflowDefinition" method="post" path="/workflows/definitions" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.create_workflow_definition(definition={}, lookup_key="<value>", name="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `definition`                                                                                                  | [models.CreateWorkflowDefinitionRequestDefinition](../../models/createworkflowdefinitionrequestdefinition.md) | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `lookup_key`                                                                                                  | *str*                                                                                                         | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `name`                                                                                                        | *str*                                                                                                         | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `retries`                                                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                              | :heavy_minus_sign:                                                                                            | Configuration to override the default retry behavior of the client.                                           |

### Response

**[models.WorkflowDefinitionResponse](../../models/workflowdefinitionresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 409                       | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_workflow_definition_by_lookup_key

Use when you know a workflow's lookup key (for example migrate-to-pro) and need the workflow and its current definition. Archived workflows are not found.

### Example Usage

<!-- UsageSnippet language="python" operationID="getWorkflowDefinitionByLookupKey" method="get" path="/workflows/definitions/lookup/{lookup_key}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.get_workflow_definition_by_lookup_key(lookup_key="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `lookup_key`                                                        | *str*                                                               | :heavy_check_mark:                                                  | Workflow lookup key                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowDefinitionResponse](../../models/workflowdefinitionresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 403, 404                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## query_workflow_definitions

Use when listing or searching the environment's workflows, each with its current version number. Definitions are not included; get a workflow by id for its definition.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryWorkflowDefinitions" method="post" path="/workflows/definitions/search" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.query_workflow_definitions()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `end_time`                                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                            | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `expand`                                                                                        | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `limit`                                                                                         | *Optional[int]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `lookup_keys`                                                                                   | List[*str*]                                                                                     | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `offset`                                                                                        | *Optional[int]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `order`                                                                                         | [Optional[models.WorkflowDefinitionFilterOrder]](../../models/workflowdefinitionfilterorder.md) | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `sort`                                                                                          | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `start_time`                                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)                            | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `status`                                                                                        | [Optional[models.Status]](../../models/status.md)                                               | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `retries`                                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                | :heavy_minus_sign:                                                                              | Configuration to override the default retry behavior of the client.                             |

### Response

**[models.ListWorkflowDefinitionsResponse](../../models/listworkflowdefinitionsresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_workflow_definition

Use when you need a workflow and its current definition, for example to open it in the builder.

### Example Usage

<!-- UsageSnippet language="python" operationID="getWorkflowDefinition" method="get" path="/workflows/definitions/{id}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.get_workflow_definition(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Workflow ID                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowDefinitionResponse](../../models/workflowdefinitionresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 403, 404                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## update_workflow_definition

Use when changing a workflow. Send the name and the whole definition; they are validated and saved as a new version, which new runs use at once. Runs already started keep their version.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateWorkflowDefinition" method="put" path="/workflows/definitions/{id}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.update_workflow_definition(id="<id>", definition={}, name="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                          | *str*                                                                                                         | :heavy_check_mark:                                                                                            | Workflow ID                                                                                                   |
| `definition`                                                                                                  | [models.UpdateWorkflowDefinitionRequestDefinition](../../models/updateworkflowdefinitionrequestdefinition.md) | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `name`                                                                                                        | *str*                                                                                                         | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `retries`                                                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                              | :heavy_minus_sign:                                                                                            | Configuration to override the default retry behavior of the client.                                           |

### Response

**[models.WorkflowDefinitionResponse](../../models/workflowdefinitionresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 404, 409                  | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## delete_workflow_definition

Use when retiring a workflow. The workflow is archived: new runs are refused, runs in flight finish, and its lookup key can be used by a new workflow.

### Example Usage

<!-- UsageSnippet language="python" operationID="deleteWorkflowDefinition" method="delete" path="/workflows/definitions/{id}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.delete_workflow_definition(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Workflow ID                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 403, 404                            | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_workflow_definition_version

Use when you need the definition of one saved version of a workflow, for example the version a run executed.

### Example Usage

<!-- UsageSnippet language="python" operationID="getWorkflowDefinitionVersion" method="get" path="/workflows/definitions/{id}/version/{version}" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.workflow.get_workflow_definition_version(id="<id>", version=955158)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Workflow ID                                                         |
| `version`                                                           | *int*                                                               | :heavy_check_mark:                                                  | Version number                                                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.WorkflowDefinitionVersionResponse](../../models/workflowdefinitionversionresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400, 403, 404                       | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |