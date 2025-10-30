
# Reward Category Entity

Reward category used to calculate rewards on a transaction

*This model accepts additional fields of type object.*

## Structure

`RewardCategoryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RewardProgramId` | `string` | Optional | Long term persistent identity of the reward program<br><br>**Constraints**: *Maximum Length*: `256` |
| `CategoryName` | `string` | Optional | Reward category name |
| `CategoryId` | `string` | Optional | Long term persistent identity of the reward category<br><br>**Constraints**: *Maximum Length*: `256` |
| `Multiplier` | `double?` | Optional | Factor used to calculate rewards accrued<br><br>**Constraints**: `>= 0` |
| `Description` | `string` | Optional | Description of the reward category |
| `FiAttributes` | [`List<FiAttributeEntity>`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "rewardProgramId": "rewardProgramId0",
  "categoryName": "categoryName4",
  "categoryId": "categoryId6",
  "multiplier": 61.1,
  "description": "description6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

