# RevenueReports

## Overview

### Available Operations

* [get_arr_waterfall](#get_arr_waterfall) - Get ARR waterfall
* [get_invoicing_schedule](#get_invoicing_schedule) - Get invoicing schedule
* [get_revenue_rollforward](#get_revenue_rollforward) - Get revenue rollforward
* [get_revenue_waterfall](#get_revenue_waterfall) - Get revenue waterfall

## get_arr_waterfall

Use when showing ARR or MRR movement across periods (month, week, or day): opening, new, expansion, contraction, churn, closing, unit counts, and NDR, with optional paged per-customer or per-customer-product items.

### Example Usage

<!-- UsageSnippet language="python" operationID="getArrWaterfall" method="post" path="/revenue_reports/arr_waterfall" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.revenue_reports.get_arr_waterfall()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [models.ArrWaterfallRequest](../../models/arrwaterfallrequest.md)   | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ArrWaterfallResponse](../../models/arrwaterfallresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400                                 | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_invoicing_schedule

Use when showing what contracts or subscriptions invoiced, voided and will still invoice per month, as invoice totals. Invoiced and void come from finalized and voided invoices on their billing date; upcoming comes from draft invoices and the invoice preview of each period not invoiced yet. Covers at most 36 months.

### Example Usage

<!-- UsageSnippet language="python" operationID="getInvoicingSchedule" method="post" path="/revenue_reports/invoicing_schedule" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.revenue_reports.get_invoicing_schedule(currency="Metical", period_end="<value>", period_start="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `currency`                                                          | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `period_end`                                                        | *str*                                                               | :heavy_check_mark:                                                  | YYYY-MM, at most 36 months from period_start                        |
| `period_start`                                                      | *str*                                                               | :heavy_check_mark:                                                  | YYYY-MM                                                             |
| `contract_ids`                                                      | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `subscription_ids`                                                  | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.InvoicingScheduleResponse](../../models/invoicingscheduleresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400                                 | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_revenue_rollforward

Use when explaining how deferred revenue, unbilled receivable or another ledger account moved in ended months: opening balance, movements by category (invoiced, earned, adjustments, payments, refunds) and closing balance, optionally per customer, contract or performance obligation.

### Example Usage

<!-- UsageSnippet language="python" operationID="getRevenueRollforward" method="post" path="/revenue_reports/rollforward" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.revenue_reports.get_revenue_rollforward(period_start="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `period_start`                                                            | *str*                                                                     | :heavy_check_mark:                                                        | YYYY-MM                                                                   |
| `accounts`                                                                | List[[models.LedgerAccountKey](../../models/ledgeraccountkey.md)]         | :heavy_minus_sign:                                                        | defaults to [deferred_revenue]                                            |
| `contract_ids`                                                            | List[*str*]                                                               | :heavy_minus_sign:                                                        | N/A                                                                       |
| `currency`                                                                | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | defaults to the currency with the most entries                            |
| `customer_ids`                                                            | List[*str*]                                                               | :heavy_minus_sign:                                                        | N/A                                                                       |
| `group_by`                                                                | List[[models.RevenueReportGroupBy](../../models/revenuereportgroupby.md)] | :heavy_minus_sign:                                                        | N/A                                                                       |
| `limit`                                                                   | *Optional[int]*                                                           | :heavy_minus_sign:                                                        | item rows per page; totals are never paged                                |
| `offset`                                                                  | *Optional[int]*                                                           | :heavy_minus_sign:                                                        | N/A                                                                       |
| `period_end`                                                              | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | YYYY-MM, an ended month; defaults to period_start                         |
| `pob_ids`                                                                 | List[*str*]                                                               | :heavy_minus_sign:                                                        | N/A                                                                       |
| `posted_by`                                                               | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | only entries posted at or before it: the books as they were then          |
| `retries`                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)          | :heavy_minus_sign:                                                        | Configuration to override the default retry behavior of the client.       |

### Response

**[models.RollforwardResponse](../../models/rollforwardresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400                                 | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |

## get_revenue_waterfall

Use when showing revenue per customer, contract or performance obligation and month: actual (posted), pending (earned, not yet posted) and scheduled (invoiced, not yet earned), with optional month-end deferred and unbilled balances. Covers at most 36 months.

### Example Usage

<!-- UsageSnippet language="python" operationID="getRevenueWaterfall" method="post" path="/revenue_reports/waterfall" -->
```python
from flexprice import Flexprice


with Flexprice(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as f_client:

    res = f_client.revenue_reports.get_revenue_waterfall(period_end="<value>", period_start="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `period_end`                                                                                                             | *str*                                                                                                                    | :heavy_check_mark:                                                                                                       | YYYY-MM, at most 36 months from period_start                                                                             |
| `period_start`                                                                                                           | *str*                                                                                                                    | :heavy_check_mark:                                                                                                       | YYYY-MM                                                                                                                  |
| `as_of`                                                                                                                  | *Optional[str]*                                                                                                          | :heavy_minus_sign:                                                                                                       | report date: months ended by it get balances, and a range ended by it is forecast at it; defaults to now                 |
| `contract_ids`                                                                                                           | List[*str*]                                                                                                              | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `currency`                                                                                                               | *Optional[str]*                                                                                                          | :heavy_minus_sign:                                                                                                       | defaults to the currency with the most entries                                                                           |
| `customer_ids`                                                                                                           | List[*str*]                                                                                                              | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `details`                                                                                                                | *Optional[bool]*                                                                                                         | :heavy_minus_sign:                                                                                                       | month-end deferred and unbilled balances                                                                                 |
| `group_by`                                                                                                               | [Optional[models.RevenueReportGroupBy]](../../models/revenuereportgroupby.md)                                            | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `limit`                                                                                                                  | *Optional[int]*                                                                                                          | :heavy_minus_sign:                                                                                                       | rows per page; totals are never paged                                                                                    |
| `offset`                                                                                                                 | *Optional[int]*                                                                                                          | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `pob_ids`                                                                                                                | List[*str*]                                                                                                              | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |
| `subscription_ids`                                                                                                       | List[*str*]                                                                                                              | :heavy_minus_sign:                                                                                                       | SubscriptionIDs keeps what the subscriptions' invoices and credit notes posted; contract revenue is not by subscription. |
| `retries`                                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                         | :heavy_minus_sign:                                                                                                       | Configuration to override the default retry behavior of the client.                                                      |

### Response

**[models.WaterfallResponse](../../models/waterfallresponse.md)**

### Errors

| Error Type                          | Status Code                         | Content Type                        |
| ----------------------------------- | ----------------------------------- | ----------------------------------- |
| models.errors.ErrorResponse         | 400                                 | application/json                    |
| models.errors.ErrorResponse         | 500                                 | application/json                    |
| models.errors.FlexpriceDefaultError | 4XX, 5XX                            | \*/\*                               |