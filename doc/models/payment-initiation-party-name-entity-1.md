
# Payment Initiation Party Name Entity 1

Name entity associated with the payment initiation party

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartyNameEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AliasName` | `string` | Optional | Alias name |
| `Detail` | [`PaymentInitiationPartyNameEntity1Detail`](../../doc/models/containers/payment-initiation-party-name-entity-1-detail.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "aliasName": "aliasName8",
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
}
```

