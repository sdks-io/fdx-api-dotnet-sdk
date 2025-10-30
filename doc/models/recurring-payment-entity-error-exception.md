
# Recurring Payment Entity Error Exception

A recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type object.*

## Structure

`RecurringPaymentEntityErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Frequency` | [`RecurringPaymentFrequency2`](../../doc/models/recurring-payment-frequency-2.md) | Required | Defines how often the payment repeats |
| `Duration` | [`RecurringPaymentDurationEntity2`](../../doc/models/recurring-payment-duration-entity-2.md) | Optional | Defines how long the payment repeats for |
| `FromAccountId` | `string` | Required | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `ToPayeeId` | `string` | Required | ID of the payee to receive funds for the payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `Amount` | `double` | Required | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `MerchantAccountId` | `string` | Optional | User's account identifier with the merchant |
| `DueDate` | `DateTime` | Required | Date that the funds are scheduled to be delivered |
| `RecurringPaymentId` | `string` | Optional | Uniquely identifies a recurring payment. Used within the API to reference a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `ScheduledTimestamp` | `DateTime?` | Optional | When the recurring payment was scheduled |
| `CancelledTimestamp` | `DateTime?` | Optional | When the recurring payment was cancelled |
| `ProcessedTimestamp` | `DateTime?` | Optional | When the last payment executed |
| `FailedTimestamp` | `DateTime?` | Optional | When the recurring payment failed |
| `Status` | [`RecurringPaymentStatus2`](../../doc/models/recurring-payment-status-2.md) | Required | Defines the status of the recurring payment |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "frequency": "BIWEEKLY",
  "fromAccountId": "fromAccountId8",
  "toPayeeId": "toPayeeId2",
  "amount": 55.96,
  "dueDate": "2021-07-15",
  "scheduledTimestamp": "07/15/2021 14:46:41",
  "cancelledTimestamp": "07/15/2021 14:46:41",
  "processedTimestamp": "07/15/2021 14:46:41",
  "failedTimestamp": "07/15/2021 14:46:41",
  "status": "PROCESSED",
  "duration": {
    "type": "NOEND",
    "numberOfTimes": 181.2,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "merchantAccountId": "merchantAccountId2",
  "recurringPaymentId": "recurringPaymentId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

