
# Debt Security Entity

An investment in a debt security

*This model accepts additional fields of type object.*

## Structure

`DebtSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ParValue` | `double?` | Optional | Par value amount |
| `DebtType` | [`DebtType2?`](../../doc/models/debt-type-2.md) | Optional | Debt type. One of COUPON, ZERO |
| `DebtClass` | [`DebtClass2?`](../../doc/models/debt-class-2.md) | Optional | Classification of debt. One of TREASURY, MUNICIPAL, CORPORATE, OTHER |
| `CouponRate` | `double?` | Optional | Bond coupon rate for next closest call date |
| `CouponDate` | `DateTime?` | Optional | Maturity date for next coupon |
| `CouponMatureFrequency` | [`CouponMatureFrequency2?`](../../doc/models/coupon-mature-frequency-2.md) | Optional | When coupons mature. One of MONTHLY, QUARTERLY,  SEMIANNUAL, ANNUAL, OTHER |
| `CallPrice` | `double?` | Optional | Bond call price |
| `YieldToCall` | `double?` | Optional | Yield to next call |
| `CallDate` | `DateTime?` | Optional | Next call date |
| `CallType` | [`CallType2?`](../../doc/models/call-type-2.md) | Optional | Type of next call. One of CALL, PUT, PREFUND, MATURITY |
| `YieldToMaturity` | `double?` | Optional | Yield to maturity |
| `BondMaturityDate` | `DateTime?` | Optional | Bond maturity date |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "couponDate": "2021-07-15",
  "callDate": "2021-07-15",
  "bondMaturityDate": "2021-07-15",
  "securityCategory": "Debt Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "parValue": 174.38,
  "debtType": "COUPON",
  "debtClass": "OTHER",
  "couponRate": 72.78
}
```

