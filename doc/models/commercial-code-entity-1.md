
# Commercial Code Entity 1

The code for a specific treasury management defined field

*This model accepts additional fields of type object.*

## Structure

`CommercialCodeEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`TreasuryManagementType?`](../../doc/models/treasury-management-type.md) | Optional | The source of Treasury Management account definition; one of BAI, BTRS, ISO, SWIFT |
| `Code` | `string` | Optional | The code of the Treasury Management defined field |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ISO",
  "code": "code4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

