
# Payment Initiation Party Name Entity

Generic entity that stores various names associated with a payment initiation party

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartyNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AliasName` | `string` | Optional | Alias name |
| `Detail` | [`PaymentInitiationPartyNameEntityDetail`](../../doc/models/containers/payment-initiation-party-name-entity-detail.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "aliasName": "aliasName0",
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

