
# Transfer for Create Entity 1

Data of the transfer request

*This model accepts additional fields of type object.*

## Structure

`TransferForCreateEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferId` | `string` | Optional | Client generated, long-term persistent identity of the transfer action. This ID should be maintained and returned by institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `FromAccountId` | `string` | Optional | Long-term persistent identity of the source account<br><br>**Constraints**: *Maximum Length*: `256` |
| `ToAccountId` | `string` | Optional | Long-term persistent identity of the destination account<br><br>**Constraints**: *Maximum Length*: `256` |
| `Amount` | `double?` | Optional | Positive amount of money to be transferred |
| `Memo` | `string` | Optional | User-entered reason for transfer<br><br>**Constraints**: *Maximum Length*: `255` |
| `PaymentDetails` | [`PaymentDetailsEntity`](../../doc/models/payment-details-entity.md) | Optional | Payment details |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transferId": "transferId8",
  "fromAccountId": "fromAccountId4",
  "toAccountId": "toAccountId0",
  "amount": 112.62,
  "memo": "memo4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

