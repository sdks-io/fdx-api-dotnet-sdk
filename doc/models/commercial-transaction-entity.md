
# Commercial Transaction Entity

A transaction on a commercial account type

*This model accepts additional fields of type object.*

## Structure

`CommercialTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ImmediateAvailableBalance` | `double?` | Optional | Immediate available balance |
| `NextDayAvailableBalance` | `double?` | Optional | Next day available balance |
| `TwoDaysPlusAvailableBalance` | `double?` | Optional | Two days plus available balance |
| `ReferenceBankId` | `string` | Optional | Reference bank id |
| `ReferenceBranchId` | `string` | Optional | Reference branch id |
| `ReferenceCustomerId` | `string` | Optional | Reference customer id |
| `CommercialCode` | [`CommercialCodeEntity1`](../../doc/models/commercial-code-entity-1.md) | Optional | The code for a specific treasury management defined field |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountCategory": "Commercial Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "postedTimestamp": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "immediateAvailableBalance": 89.1,
  "nextDayAvailableBalance": 186.56,
  "twoDaysPlusAvailableBalance": 86.66,
  "referenceBankId": "referenceBankId4",
  "referenceBranchId": "referenceBranchId8"
}
```

