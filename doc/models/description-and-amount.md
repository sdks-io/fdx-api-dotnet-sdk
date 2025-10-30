
# Description and Amount

Description and amount pair used on IRS W-2, etc.

*This model accepts additional fields of type object.*

## Structure

`DescriptionAndAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Optional | Description |
| `Amount` | `double?` | Optional | Amount |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description0",
  "amount": 4.82,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

