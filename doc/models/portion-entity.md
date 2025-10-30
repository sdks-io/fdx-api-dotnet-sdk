
# Portion Entity

An asset allocation with class and percentage

*This model accepts additional fields of type object.*

## Structure

`PortionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AssetClass` | [`AssetClass2?`](../../doc/models/asset-class-2.md) | Optional | The asset class for this allocation |
| `Percent` | `double?` | Optional | The percentage of this allocation |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "MONEYMARKET",
  "percent": 142.7,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

