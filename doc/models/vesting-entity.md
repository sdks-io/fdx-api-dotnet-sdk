
# Vesting Entity

Represents the vesting of ownership of an investment account

*This model accepts additional fields of type object.*

## Structure

`VestingEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `VestingDate` | `DateTime?` | Optional | Vesting date |
| `Symbol` | `string` | Optional | Security symbol |
| `StrikePrice` | `double?` | Optional | Strike price |
| `VestingPercentage` | `double?` | Optional | Vesting percentage |
| `OtherVestAmount` | `double?` | Optional | Other vested amount |
| `OtherVestPercentage` | `double?` | Optional | Other vested percentage |
| `VestedBalance` | `double?` | Optional | Vested balance |
| `UnVestedBalance` | `double?` | Optional | Unvested balance |
| `VestedQuantity` | `double?` | Optional | Vested quantity |
| `UnVestedQuantity` | `double?` | Optional | Unvested quantity |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "vestingDate": "2021-07-15",
  "symbol": "symbol2",
  "strikePrice": 29.46,
  "vestingPercentage": 3.96,
  "otherVestAmount": 120.96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

