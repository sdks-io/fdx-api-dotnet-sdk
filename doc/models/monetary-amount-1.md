
# Monetary Amount 1

Total gross pay for covered period

*This model accepts additional fields of type object.*

## Structure

`MonetaryAmount1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double` | Required | The monetary amount |
| `Currency` | [`Iso4217CurrencyCode?`](../../doc/models/iso-4217-currency-code.md) | Optional | Currency code of the monetary amount |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 17.02,
  "currency": "CRC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

