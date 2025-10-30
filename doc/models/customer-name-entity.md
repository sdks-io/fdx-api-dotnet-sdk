
# Customer Name Entity

The customer's name

*This model accepts additional fields of type object.*

## Structure

`CustomerNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `First` | `string` | Optional | First name |
| `Middle` | `string` | Optional | Middle initial |
| `Last` | `string` | Optional | Last name |
| `Suffix` | `string` | Optional | Generational or academic suffix |
| `Prefix` | `string` | Optional | Name prefix, e.g. Mr. |
| `Company` | `string` | Optional | Company name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "first": "first2",
  "middle": "middle2",
  "last": "last6",
  "suffix": "suffix6",
  "prefix": "prefix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

