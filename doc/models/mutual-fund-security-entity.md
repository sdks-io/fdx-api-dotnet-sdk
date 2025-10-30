
# Mutual Fund Security Entity

A mutual fund

*This model accepts additional fields of type object.*

## Structure

`MutualFundSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MutualFundType` | [`MutualFundType2?`](../../doc/models/mutual-fund-type-2.md) | Optional | Mutual fund type. One of OPENEND, CLOSEEND, OTHER |
| `UnitsStreet` | `double?` | Optional | Units in the FI's street name, positive quantity |
| `UnitsUser` | `double?` | Optional | Units in user's name directly, positive  quantity |
| `ReinvestDividends` | `bool?` | Optional | Reinvest dividends |
| `ReinvestCapitalGains` | `bool?` | Optional | Reinvest capital gains |
| `Yield` | `double?` | Optional | Current yield reported as portion of the fund's assets |
| `YieldAsOfDate` | `DateTime?` | Optional | As-of date for yield value |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "yieldAsOfDate": "2021-07-15",
  "securityCategory": "Mutual Fund Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "mutualFundType": "OTHER",
  "unitsStreet": 19.58,
  "unitsUser": 190.5,
  "reinvestDividends": false,
  "reinvestCapitalGains": false
}
```

