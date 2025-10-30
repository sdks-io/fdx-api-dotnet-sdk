
# Industry Code

Industry code and type

*This model accepts additional fields of type object.*

## Structure

`IndustryCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`IndustryClassificationSystem?`](../../doc/models/industry-classification-system.md) | Optional | Code type |
| `Code` | `string` | Optional | Code value |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "BICS",
  "code": "code2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

