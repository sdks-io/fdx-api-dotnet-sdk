
# Transaction

Base entity for financial transactions

*This model accepts additional fields of type object.*

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountCategory` | `string` | Optional | - |
| `AccountId` | `string` | Optional | Corresponds to AccountId in Account<br><br>**Constraints**: *Maximum Length*: `256` |
| `TransactionId` | `string` | Optional | Long term persistent identity of the transaction (unique to account)<br><br>**Constraints**: *Maximum Length*: `256` |
| `ReferenceTransactionId` | `string` | Optional | For reverse postings, the identity of the transaction being reversed. For the correction transaction, the identity of the reversing post. For credit card posting transactions, the identity of the authorization transaction<br><br>**Constraints**: *Maximum Length*: `256` |
| `PostedTimestamp` | `DateTime?` | Optional | The date and time that the transaction was posted to the account. If not provided then TransactionTimestamp can be used as PostedTimeStamp |
| `TransactionTimestamp` | `DateTime?` | Optional | The date and time that the transaction was added to the server backend systems |
| `Description` | `string` | Optional | The description of the transaction, such as information about a merchant's name or place of business in a manner that is user friendly and accessible to the customer |
| `Memo` | `string` | Optional | Secondary transaction description<br><br>**Constraints**: *Maximum Length*: `255` |
| `DebitCreditMemo` | [`DebitCreditMemo2?`](../../doc/models/debit-credit-memo-2.md) | Optional | DEBIT, CREDIT, MEMO |
| `Category` | `string` | Optional | Transaction category, preferably MCC or SIC. |
| `SubCategory` | `string` | Optional | Transaction category detail specifying the standard of the transaction category. For example, "MCC" |
| `Reference` | `string` | Optional | A tracking reference identifier |
| `Status` | [`TransactionStatus2?`](../../doc/models/transaction-status-2.md) | Optional | PENDING, MEMO, POSTED, AUTHORIZATION |
| `Amount` | `double?` | Optional | The amount of money in the account currency |
| `ForeignAmount` | `double?` | Optional | The amount of money in the foreign currency |
| `ForeignCurrency` | [`Iso4217CurrencyCode2?`](../../doc/models/iso-4217-currency-code-2.md) | Optional | The ISO 4217 code of the foreign currency |
| `ImageIds` | `List<string>` | Optional | Array of Image Identifiers (unique to this transaction) used to retrieve Images of check or transaction receipt |
| `LineItem` | [`List<LineItemEntity>`](../../doc/models/line-item-entity.md) | Optional | Breakdown of the transaction details |
| `Reward` | [`TransactionRewardEntity2`](../../doc/models/transaction-reward-entity-2.md) | Optional | Rewards earned with this transaction |
| `FiAttributes` | [`List<FiAttributeEntity>`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this transaction) used to retrieve images of checks or transaction receipts |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "postedTimestamp": "07/15/2021 14:46:41",
  "transactionTimestamp": "07/15/2021 14:46:41",
  "accountCategory": "Transaction",
  "accountId": "accountId4",
  "transactionId": "transactionId4",
  "referenceTransactionId": "referenceTransactionId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

