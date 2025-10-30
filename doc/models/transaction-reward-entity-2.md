
# Transaction Reward Entity 2

Rewards earned with this transaction

*This model accepts additional fields of type object.*

## Structure

`TransactionRewardEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryId` | `string` | Optional | Long term persistent identity of the reward category. This ID is mapped to a category definition returned by calling the getRewardProgramCategories operation<br><br>**Constraints**: *Maximum Length*: `256` |
| `Accrued` | `double?` | Optional | Reward units accrued on this transaction |
| `Adjusted` | `double?` | Optional | Reward units adjusted on this transaction |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "categoryId": "categoryId2",
  "accrued": 131.76,
  "adjusted": 128.82,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

