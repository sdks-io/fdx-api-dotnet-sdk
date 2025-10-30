
# Pension Source Entity

The source of pension funds

*This model accepts additional fields of type object.*

## Structure

`PensionSourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DisplayName` | `string` | Optional | Name of the source |
| `Amount` | `double?` | Optional | Benefit Amount |
| `PaymentOption` | `string` | Optional | Form of payment |
| `AsOfDate` | `DateTime?` | Optional | Date benefit was calculated |
| `Frequency` | [`PaymentFrequency3?`](../../doc/models/payment-frequency-3.md) | Optional | ANNUALLY, BIWEEKLY, DAILY, MONTHLY, SEMIANNUALLY, SEMIMONTHLY, WEEKLY |
| `StartDate` | `DateTime?` | Optional | Assumed retirement date. As of date amount is payable |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "asOfDate": "2021-07-15",
  "startDate": "2021-07-15",
  "displayName": "displayName6",
  "amount": 39.82,
  "paymentOption": "paymentOption2",
  "frequency": "DAILY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

