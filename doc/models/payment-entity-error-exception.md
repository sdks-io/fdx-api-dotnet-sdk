
# Payment Entity Error Exception

Represents a payment

*This model accepts additional fields of type object.*

## Structure

`PaymentEntityErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FromAccountId` | `string` | Required | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `ToPayeeId` | `string` | Required | ID of the payee to receive funds for the payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `Amount` | `double` | Required | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `MerchantAccountId` | `string` | Optional | User's account identifier with the merchant |
| `DueDate` | `DateTime` | Required | Date that the funds are scheduled to be delivered |
| `PaymentId` | `string` | Required | Uniquely identifies a payment. Used within the API to reference a payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `RecurringPaymentId` | `string` | Optional | The recurring payment that spawned this payment. Null if payment is not associated with a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `ScheduledTimestamp` | `DateTime?` | Optional | When the payment was scheduled |
| `ProcessedTimestamp` | `DateTime?` | Optional | When the payment was processed |
| `FailedTimestamp` | `DateTime?` | Optional | When the payment failed. Includes when the payment was determined to lack sufficient funds |
| `CancelledTimestamp` | `DateTime?` | Optional | When the payment was cancelled |
| `StartedProcessingTimestamp` | `DateTime?` | Optional | When the payment execution started |
| `Status` | [`PaymentStatus3`](../../doc/models/payment-status-3.md) | Required | Defines the status of the payment |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links to related payment entities |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "fromAccountId": "fromAccountId0",
  "toPayeeId": "toPayeeId4",
  "amount": 117.88,
  "dueDate": "2021-07-15",
  "paymentId": "paymentId8",
  "scheduledTimestamp": "07/15/2021 14:46:41",
  "processedTimestamp": "07/15/2021 14:46:41",
  "failedTimestamp": "07/15/2021 14:46:41",
  "cancelledTimestamp": "07/15/2021 14:46:41",
  "startedProcessingTimestamp": "07/15/2021 14:46:41",
  "status": "NOFUNDS",
  "merchantAccountId": "merchantAccountId4",
  "recurringPaymentId": "recurringPaymentId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

