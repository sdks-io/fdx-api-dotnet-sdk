
# Page Metadata

Offset IDs for navigating result sets

*This model accepts additional fields of type object.*

## Structure

`PageMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NextOffset` | `string` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `PrevOffset` | `string` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `TotalElements` | `int?` | Optional | Total number of elements |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "nextOffset": "2",
  "prevOffset": "1",
  "totalElements": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

