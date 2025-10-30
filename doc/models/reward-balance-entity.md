
# Reward Balance Entity

Reward program balance

*This model accepts additional fields of type object.*

## Structure

`RewardBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name used to denominate the balance |
| `Type` | [`RewardType2?`](../../doc/models/reward-type-2.md) | Optional | The type of the reward balance - CASHBACK, MILES, POINTS |
| `Balance` | `double?` | Optional | Total units available for redemption at time of download |
| `AccruedYtd` | `double?` | Optional | Total units accrued in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `RedeemedYtd` | `double?` | Optional | Total units redeemed in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `Qualifying` | `bool?` | Optional | Balance used for qualifying purposes<br><br>**Default**: `false` |
| `FiAttributes` | [`List<FiAttributeEntity>`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "qualifying": false,
  "name": "name6",
  "type": "CASHBACK",
  "balance": 78.5,
  "accruedYtd": 44.46,
  "redeemedYtd": 192.66,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

