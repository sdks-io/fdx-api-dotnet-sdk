
# Investment Loan Entity

Any loan information against an investment account

*This model accepts additional fields of type object.*

## Structure

`InvestmentLoanEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LoanId` | `string` | Optional | Unique identifier for this loan |
| `LoanDescription` | `string` | Optional | Description of loan |
| `InitialLoanBalance` | `double?` | Optional | Initial loan balance amount |
| `LoanStartDate` | `DateTime?` | Optional | Start date of the loan |
| `CurrentLoanBalance` | `double?` | Optional | Current loan principal balance amount |
| `DateAsOf` | `DateTime?` | Optional | Date and time of current loan balance |
| `LoanRate` | `double?` | Optional | Loan annual interest rate for the loan |
| `LoanPaymentAmount` | `double?` | Optional | Loan payment amount |
| `LoanPaymentFrequency` | [`LoanPaymentFrequency2?`](../../doc/models/loan-payment-frequency-2.md) | Optional | WEEKLY, BIWEEKLY, TWICEMONTHLY, MONTHLY, FOURWEEKS, BIMONTHLY, QUARTERLY, SEMIANNUALLY, ANNUALLY, OTHER |
| `LoanPaymentInitial` | `double?` | Optional | Initial number of loan payments |
| `LoanPaymentsRemaining` | `int?` | Optional | Remaining number of loan payments |
| `LoanMaturityDate` | `DateTime?` | Optional | Expected loan end date |
| `LoanInterestToDate` | `double?` | Optional | Total interest paid to date on this loan |
| `LoanTotalProjectedInterest` | `double?` | Optional | Total projected interest to be paid on this loan |
| `LoanNextPaymentDate` | `DateTime?` | Optional | The next payment date for the loan |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "loanStartDate": "2021-07-15",
  "dateAsOf": "07/15/2021 14:46:41",
  "loanMaturityDate": "2021-07-15",
  "loanNextPaymentDate": "2021-07-15",
  "loanId": "loanId6",
  "loanDescription": "loanDescription0",
  "initialLoanBalance": 46.64,
  "currentLoanBalance": 48.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

