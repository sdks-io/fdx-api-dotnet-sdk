
# Currency Entity 4

Account currency

*This model accepts additional fields of type object.*

## Structure

`CurrencyEntity4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrencyRate` | `double?` | Optional | Currency rate between original and converted currency |
| `CurrencyCode` | [`Iso4217CurrencyCode?`](../../doc/models/iso-4217-currency-code.md) | Optional | ISO 4217 currency code |
| `OriginalCurrencyCode` | [`Iso4217CurrencyCode1?`](../../doc/models/iso-4217-currency-code-1.md) | Optional | Original ISO 4217 currency code |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "currencyRate": 245.5,
  "currencyCode": "GIP",
  "originalCurrencyCode": "XXX",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

