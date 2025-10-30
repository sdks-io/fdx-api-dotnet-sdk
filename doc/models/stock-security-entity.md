
# Stock Security Entity

A stock security

*This model accepts additional fields of type object.*

## Structure

`StockSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UnitsStreet` | `double?` | Optional | The units in the FI's street name as a positive quantity |
| `UnitsUser` | `double?` | Optional | The units in user's name directly as a positive quantity |
| `ReinvestDividends` | `bool?` | Optional | Selection to reinvest dividends |
| `StockType` | [`StockType2?`](../../doc/models/stock-type-2.md) | Optional | COMMON, PREFERRED, CONVERTIBLE, OTHER |
| `Yield` | `double?` | Optional | The current yield |
| `YieldAsOfDate` | `DateTime?` | Optional | Yield as-of date |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "yieldAsOfDate": "2021-07-15",
  "securityCategory": "Stock Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "unitsStreet": 42.06,
  "unitsUser": 168.02,
  "reinvestDividends": false,
  "stockType": "COMMON",
  "yield": 135.68
}
```

