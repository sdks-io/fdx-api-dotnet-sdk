
# Availability Entity 1

Whether and how this API is currently supported

*This model accepts additional fields of type object.*

## Structure

`AvailabilityEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | [`AvailabilityStatus3?`](../../doc/models/availability-status-3.md) | Optional | Status of API availability |
| `Description` | `string` | Optional | Description of availability status |
| `OperationId` | [`FdxResourceOperationId3?`](../../doc/models/fdx-resource-operation-id-3.md) | Optional | Operation ID (e.g. name) for this Availability |
| `PlannedAvailability` | [`List<PlannedAvailabilityEntity>`](../../doc/models/planned-availability-entity.md) | Optional | Provider's plan for API availability |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": "MAINTENANCE",
  "description": "description4",
  "operationId": "createPaymentMethod",
  "plannedAvailability": [
    {
      "status": "MAINTENANCE",
      "description": "description6",
      "startTime": "2016-03-13T12:52:32.123Z",
      "endTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

