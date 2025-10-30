
# Transfer Entity

A single transfer of money. Refer to Transfers for a list of multiple transfers.

*This model accepts additional fields of type object.*

## Structure

`TransferEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferId` | `string` | Optional | Client generated, long-term persistent identity of the transfer action. This ID should be maintained and returned by institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `FromAccountId` | `string` | Optional | Long-term persistent identity of the source account<br><br>**Constraints**: *Maximum Length*: `256` |
| `ToAccountId` | `string` | Optional | Long-term persistent identity of the destination account<br><br>**Constraints**: *Maximum Length*: `256` |
| `Amount` | `double?` | Optional | Positive amount of money to be transferred |
| `Memo` | `string` | Optional | User-entered reason for transfer<br><br>**Constraints**: *Maximum Length*: `255` |
| `PaymentDetails` | [`PaymentDetailsEntity`](../../doc/models/payment-details-entity.md) | Optional | Payment details |
| `ReferenceId` | `string` | Optional | Long-term persistent identifier for transfer attempt<br><br>**Constraints**: *Maximum Length*: `256` |
| `Status` | [`PaymentStatus1?`](../../doc/models/payment-status-1.md) | Optional | CANCELLED, FAILED, NOFUNDS, PROCESSED, PROCESSING, SCHEDULED |
| `TransferTime` | `DateTime?` | Optional | Date of transfer attempt |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transferTime": "07/15/2021 14:46:41",
  "transferId": "transferId6",
  "fromAccountId": "fromAccountId2",
  "toAccountId": "toAccountId2",
  "amount": 204.6,
  "memo": "memo2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

