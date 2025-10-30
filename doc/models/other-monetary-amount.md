
# Other Monetary Amount

A monetary amount with its source name and its currency code

*This model accepts additional fields of type object.*

## Structure

`OtherMonetaryAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double` | Required | The monetary amount |
| `Currency` | [`Iso4217CurrencyCode?`](../../doc/models/iso-4217-currency-code.md) | Optional | Currency code of the monetary amount |
| `Name` | `string` | Optional | The source name of this monetary amount |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 203.16,
  "currency": "QAR",
  "name": "name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

