
# Payment Details Entity

Breakdown of payment details

*This model accepts additional fields of type object.*

## Structure

`PaymentDetailsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PrincipalAmount` | `double?` | Optional | The amount of payment applied to principal |
| `InterestAmount` | `double?` | Optional | The amount of payment applied to interest |
| `InsuranceAmount` | `double?` | Optional | The amount of payment applied to life/health/accident insurance on the loan |
| `EscrowAmount` | `double?` | Optional | The amount of payment applied to escrow |
| `PmiAmount` | `double?` | Optional | The amount of payment applied to PMI |
| `FeesAmount` | `double?` | Optional | The amount of payment applied to fees |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "principalAmount": 241.1,
  "interestAmount": 61.42,
  "insuranceAmount": 189.54,
  "escrowAmount": 210.84,
  "pmiAmount": 88.12,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

