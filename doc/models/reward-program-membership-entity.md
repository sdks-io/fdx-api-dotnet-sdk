
# Reward Program Membership Entity

Details of a single membership in a reward programs

*This model accepts additional fields of type object.*

## Structure

`RewardProgramMembershipEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIds` | `List<string>` | Optional | accountIds associated to the reward program<br><br>**Constraints**: *Unique Items Required*, *Maximum Length*: `256` |
| `CustomerId` | `string` | Optional | Long-term persistent identity of the associated Customer<br><br>**Constraints**: *Maximum Length*: `256` |
| `MemberId` | `string` | Optional | Long term persistent identity of the program member<br><br>**Constraints**: *Maximum Length*: `256` |
| `MemberNumber` | `string` | Optional | Reward program membership number |
| `MemberTier` | `string` | Optional | If the reward program is tiered, member's current tier |
| `BusinessOrConsumer` | [`BusinessOrConsumerType1?`](../../doc/models/business-or-consumer-type-1.md) | Optional | BUSINESS or CONSUMER membership |
| `Balances` | [`List<RewardBalanceEntity>`](../../doc/models/reward-balance-entity.md) | Optional | Array of balances<br><br>**Constraints**: *Minimum Items*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIds": [
    "accountIds1"
  ],
  "customerId": "customerId0",
  "memberId": "memberId6",
  "memberNumber": "memberNumber0",
  "memberTier": "memberTier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

