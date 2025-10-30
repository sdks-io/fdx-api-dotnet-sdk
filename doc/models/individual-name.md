
# Individual Name

First name, middle initial, last name, suffix fields

*This model accepts additional fields of type object.*

## Structure

`IndividualName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `First` | `string` | Optional | First name |
| `Middle` | `string` | Optional | Middle initial |
| `Last` | `string` | Optional | Last name |
| `Suffix` | `string` | Optional | Generational or academic suffix |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "first": "first2",
  "middle": "middle2",
  "last": "last4",
  "suffix": "suffix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

