
# Fi Portion Entity

Financial Institution-specific asset allocation

*This model accepts additional fields of type object.*

## Structure

`FiPortionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AssetClass` | `string` | Optional | Financial Institution-specific asset class |
| `Percent` | `double?` | Optional | Percentage of asset class that falls under this asset |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "assetClass0",
  "percent": 210.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

