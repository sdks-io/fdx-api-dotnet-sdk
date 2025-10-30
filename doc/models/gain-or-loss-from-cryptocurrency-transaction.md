
# Gain or Loss From Cryptocurrency Transaction

Tax information for a single cryptocurrency transaction. If reported on Form 1099-B, use Tax1099B and SecurityDetail instead of this entity.

*This model accepts additional fields of type object.*

## Structure

`GainOrLossFromCryptocurrencyTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CryptocurrencyName` | `string` | Optional | Cryptocurrency name (e.g. Bitcoin) |
| `Symbol` | `string` | Optional | Cryptocurrency abbreviation or symbol (e.g. BTC) |
| `Quantity` | `double?` | Optional | Quantity (e.g. 0.0125662) |
| `SaleDescription` | `string` | Optional | Description of property (1099-B box 1a) |
| `DateAcquired` | `DateTime?` | Optional | Date acquired (1099-B box 1b) |
| `VariousDatesAcquired` | `bool?` | Optional | Acquired on various dates (1099-B box 1b) |
| `DateOfSale` | `DateTime?` | Optional | Date sold or disposed (1099-B box 1c) |
| `SalesPrice` | `double?` | Optional | Proceeds (not price per share, 1099-B box 1d) |
| `CostBasis` | `double?` | Optional | Cost or other basis (1099-B box 1e) |
| `LongOrShort` | [`PositionType?`](../../doc/models/position-type.md) | Optional | LONG or SHORT (1099-B box 2) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateAcquired": "2021-07-15",
  "dateOfSale": "2021-07-15",
  "cryptocurrencyName": "cryptocurrencyName6",
  "symbol": "symbol0",
  "quantity": 100.14,
  "saleDescription": "saleDescription2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

