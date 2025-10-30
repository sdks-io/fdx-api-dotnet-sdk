
# Investment Transaction Entity

Specific transaction information

*This model accepts additional fields of type object.*

## Structure

`InvestmentTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionType` | [`InvestmentTransactionType2?`](../../doc/models/investment-transaction-type-2.md) | Optional | PURCHASED, SOLD, PURCHASEDTOCOVER, ADJUSTMENT, PURCHASETOOPEN, PURCHASETOCLOSE, SOLDTOOPEN, SOLDTOCLOSE, INTEREST, MARGININTEREST, REINVESTOFINCOME, RETURNOFCAPITAL, TRANSFER, CONTRIBUTION, FEE, OPTIONEXERCISE, OPTIONEXPIRATION, DIVIDEND, DIVIDENDREINVEST, SPLIT, CLOSURE, INCOME, EXPENSE, CLOSUREOPT, INVEXPENSE, JRNLSEC, JRNLFUND, OTHER, DIV, SRVCHG, DEP, DEPOSIT, ATM, POS, XFER, CHECK, PAYMENT, CASH, DIRECTDEP, DIRECTDEBIT, REPEATPMT |
| `Shares` | `double?` | Optional | Required for stock, mutual funds. Number of shares (with decimals). Negative numbers indicate securities are being removed from the account |
| `FaceValue` | `double?` | Optional | Cash value for bonds |
| `Price` | `double?` | Optional | Unit purchase price |
| `SecurityId` | `string` | Optional | Unique identifier of security |
| `SecurityIdType` | [`SecurityIdType1?`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `SecurityType` | [`SecurityType2?`](../../doc/models/security-type-2.md) | Optional | BOND, DEBT, DIGITALASSET, MUTUALFUND, OPTION, OTHER, STOCK, SWEEP |
| `Symbol` | `string` | Optional | Ticker symbol |
| `Markup` | `double?` | Optional | Portion of unit price that is attributed to the dealer markup |
| `Commission` | `double?` | Optional | Transaction commission |
| `Taxes` | `double?` | Optional | Taxes on the trade |
| `Fees` | `double?` | Optional | Fees applied to the trade |
| `Load` | `double?` | Optional | Load on the transaction |
| `Inv401KSource` | [`Investment401KSourceType2?`](../../doc/models/investment-401-k-source-type-2.md) | Optional | Source of money. One of PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST |
| `ConfirmationNumber` | `string` | Optional | Confirmation number of the transaction |
| `FractionalCash` | `double?` | Optional | Cash for fractional units (used for stock splits) |
| `IncomeType` | [`IncomeType2?`](../../doc/models/income-type-2.md) | Optional | Type of investment income. One of CGLONG (capital gains-long term), CGSHORT (capital gains-short term), MISC |
| `OldUnits` | `double?` | Optional | Number of shares before split |
| `SplitRatioNumerator` | `double?` | Optional | Split ratio numerator |
| `SplitRatioDenominator` | `double?` | Optional | Split ratio denominator |
| `NewUnits` | `double?` | Optional | Number of shares after split |
| `SubAccountSec` | [`SubAccountType1?`](../../doc/models/sub-account-type-1.md) | Optional | Sub-account security Type. One of CASH, MARGIN, SHORT, OTHERS |
| `SubAccountFund` | [`SubAccountType2?`](../../doc/models/sub-account-type-2.md) | Optional | From which account money came in. One of CASH, MARGIN, SHORT, OTHERS |
| `LoanId` | `string` | Optional | For 401k accounts only. This indicates the transaction was due to a loan or a loan repayment |
| `LoanPrincipal` | `double?` | Optional | How much loan pre-payment is principal |
| `LoanInterest` | `double?` | Optional | How much loan pre-payment is interest |
| `PayrollDate` | `DateTime?` | Optional | The date for the 401k transaction was obtained in payroll |
| `PriorYearContrib` | `bool?` | Optional | Indicates this buy was made using prior year's contribution |
| `Withholding` | `double?` | Optional | Federal tax withholding |
| `TaxExempt` | `bool?` | Optional | Tax-exempt transaction |
| `Gain` | `double?` | Optional | For sales |
| `StateWithholding` | `double?` | Optional | State tax withholding |
| `Penalty` | `double?` | Optional | Indicates amount withheld due to a penalty |
| `RunningBalance` | `double?` | Optional | Running balance of the position |
| `UnitPrice` | `double?` | Optional | Price per commonly-quoted unit. Does not include markup/markdown, unitprice. Share price for stocks, mutual funds, and others. Percentage of par for bonds. Per share (not contract) for options |
| `Units` | `double?` | Optional | For security-based actions other than stock splits, quantity. Shares for stocks, mutual funds, and others. Face value for bonds. Contracts for options |
| `UnitType` | [`UnitType1?`](../../doc/models/unit-type-1.md) | Optional | SHARES, CURRENCY |
| `TransactionReason` | [`TransactionReason2?`](../../doc/models/transaction-reason-2.md) | Optional | Reason for this transaction; CALL (the debt was called), SELL (the debt was sold), MATURITY (the debt reached maturity) |
| `AccruedInterest` | `double?` | Optional | Accrued interest |
| `TransferAction` | [`InvestmentTransferActionDirection2?`](../../doc/models/investment-transfer-action-direction-2.md) | Optional | Transfer direction |
| `PositionType` | [`PositionType1?`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `DigitalUnits` | `string` | Optional | Full precision unit number, unlimited digits after decimal point |
| `SettlementTimestamp` | `DateTime?` | Optional | When the trade settled |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "postedTimestamp": "07/15/2021 14:46:41",
  "transactionTimestamp": "07/15/2021 14:46:41",
  "payrollDate": "2021-07-15",
  "settlementTimestamp": "07/15/2021 14:46:41",
  "accountCategory": "Investment Transaction entity",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "transactionType": "ADJUSTMENT",
  "shares": 55.78,
  "faceValue": 10.94,
  "price": 166.68,
  "securityId": "securityId0"
}
```

