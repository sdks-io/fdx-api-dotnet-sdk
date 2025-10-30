
# Bills Entity

The payments due on an account

*This model accepts additional fields of type object.*

## Structure

`BillsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalPaymentDue` | `double?` | Optional | Total payment due or next payment due.  Monthly payment due for loans |
| `MinimumPaymentDue` | `double?` | Optional | The minimum amount which is due |
| `DueDate` | `DateTime?` | Optional | The date that the payment is due |
| `AutoPayEnabled` | `bool?` | Optional | Whether the user's bill is paid automatically |
| `AutoPayAmount` | `double?` | Optional | The amount of money the user has set to autopay this bill |
| `AutoPayDate` | `DateTime?` | Optional | The date the autopayment is set to trigger for this bill |
| `PastDueAmount` | `double?` | Optional | The amount that the user should have already paid. The value is negative if user owes money |
| `LastPaymentAmount` | `double?` | Optional | The amount of the most recent payment |
| `LastPaymentDate` | `DateTime?` | Optional | The date of most recent payment |
| `StatementBalance` | `double?` | Optional | The amount of the last statement.  The value is negative if the user owes money |
| `StatementDate` | `DateTime?` | Optional | The date the statement was issued |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dueDate": "2021-07-15",
  "autoPayDate": "2021-07-15",
  "lastPaymentDate": "2021-07-15",
  "statementDate": "2021-07-15",
  "totalPaymentDue": 96.96,
  "minimumPaymentDue": 121.4,
  "autoPayEnabled": false,
  "autoPayAmount": 131.44,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

