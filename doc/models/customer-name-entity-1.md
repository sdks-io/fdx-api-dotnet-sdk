
# Customer Name Entity 1

The name of an individual in their role as a customer

*This model accepts additional fields of type object.*

## Structure

`CustomerNameEntity1`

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
  "first": "first4",
  "middle": "middle4",
  "last": "last2",
  "suffix": "suffix2",
  "prefix": "prefix6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

