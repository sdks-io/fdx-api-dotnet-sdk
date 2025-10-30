
# Payment Initiation Party Name Entity 3

Details of the name

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartyNameEntity3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AliasName` | `string` | Optional | Alias name |
| `Detail` | [`PaymentInitiationPartyNameEntity3Detail`](../../doc/models/containers/payment-initiation-party-name-entity-3-detail.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "aliasName": "aliasName4",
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

