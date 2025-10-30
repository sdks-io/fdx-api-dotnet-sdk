
# Tax Lot Entity

Block of securities receiving the same tax treatment

*This model accepts additional fields of type object.*

## Structure

`TaxLotEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OriginalPurchaseDate` | `DateTime?` | Optional | Lot acquired date |
| `Quantity` | `double?` | Optional | Lot quantity |
| `PurchasedPrice` | `double?` | Optional | Original purchase price |
| `CostBasis` | `double?` | Optional | Total amount of money spent acquiring this lot including any fees or commission expenses incurred |
| `CurrentValue` | `double?` | Optional | Lot market value |
| `PositionType` | [`PositionType1?`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "originalPurchaseDate": "2021-07-15",
  "quantity": 125.82,
  "purchasedPrice": 164.26,
  "costBasis": 46.96,
  "currentValue": 114.92,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

