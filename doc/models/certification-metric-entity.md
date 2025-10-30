
# Certification Metric Entity

A single certification performance metric

*This model accepts additional fields of type object.*

## Structure

`CertificationMetricEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportStartTimestamp` | `DateTime?` | Optional | When the reported metrics period began |
| `ReportEndTimestamp` | `DateTime?` | Optional | When the reported metrics period ended |
| `MetricsName` | `string` | Optional | Any provider descriptive name for the measurement. Optional, can be omitted if operationIds are returned |
| `OperationIds` | [`List<FdxResourceOperationId>`](../../doc/models/fdx-resource-operation-id.md) | Optional | One or more Operation IDs for which these metrics apply. Optional, can be omitted if metricsName is returned |
| `ResponseTimeAverage` | `double?` | Optional | The self-reported average response time in milliseconds for all combined data responses |
| `AverageUpTime` | `double?` | Optional | See the Certification Performance section that describes how this measurement will be calculated, defines the % of availability during the measurement |
| `ReportTimestamp` | `DateTime?` | Optional | Time when these performance and availability metrics were created |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "reportStartTimestamp": "07/15/2021 14:46:41",
  "reportEndTimestamp": "07/15/2021 14:46:41",
  "reportTimestamp": "07/15/2021 14:46:41",
  "metricsName": "metricsName2",
  "operationIds": [
    "getPaymentsForRecurringPayment",
    "getRecurringPayment"
  ],
  "responseTimeAverage": 130.24,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

