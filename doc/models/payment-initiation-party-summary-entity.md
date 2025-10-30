
# Payment Initiation Party Summary Entity

Summary of a payment initiation party

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartySummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInitiationPartyId` | `string` | Optional | Unique identifier of a payment initiation party |
| `Name` | [`PaymentInitiationPartyNameEntity3`](../../doc/models/payment-initiation-party-name-entity-3.md) | Optional | Details of the name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "paymentInitiationPartyId": "paymentInitiationPartyId6",
  "name": {
    "aliasName": "aliasName2",
    "detail": {
      "companyName": "companyName0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

