
# Recurring Payment for Update Entity

Used to create or update a recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type object.*

## Structure

`RecurringPaymentForUpdateEntity`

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
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "frequency": "WEEKLY",
  "fromAccountId": "fromAccountId4",
  "toPayeeId": "toPayeeId8",
  "amount": 136.12,
  "dueDate": "2021-07-15",
  "duration": {
    "type": "NOEND",
    "numberOfTimes": 181.2,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "merchantAccountId": "merchantAccountId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

