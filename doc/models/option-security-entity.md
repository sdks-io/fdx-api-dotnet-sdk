
# Option Security Entity

An option

*This model accepts additional fields of type object.*

## Structure

`OptionSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Secured` | [`Secured2?`](../../doc/models/secured-2.md) | Optional | How the option is secured. One of NAKED, COVERED |
| `OptionType` | [`OptionType2?`](../../doc/models/option-type-2.md) | Optional | Option type. One of PUT, CALL |
| `StrikePrice` | `double?` | Optional | Strike price / Unit price |
| `ExpireDate` | `DateTime?` | Optional | Expiration date of option |
| `SharesPerContract` | `double?` | Optional | Shares per contract |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "expireDate": "2021-07-15",
  "securityCategory": "Option Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "secured": "COVERED",
  "optionType": "CALL",
  "strikePrice": 190.26,
  "sharesPerContract": 151.06
}
```

