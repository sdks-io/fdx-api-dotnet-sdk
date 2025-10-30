
# Commercial Balance Entity

A specific treasury management defined balance

*This model accepts additional fields of type object.*

## Structure

`CommercialBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CommercialCode` | [`CommercialCodeEntity1`](../../doc/models/commercial-code-entity-1.md) | Optional | The code for a specific treasury management defined field |
| `Amount` | `double?` | Optional | The treasury management balance amount |
| `Memo` | `string` | Optional | Memo field for the treasury management balance amount |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "commercialCode": {
    "type": "ISO",
    "code": "code6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "amount": 62.36,
  "memo": "memo8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

