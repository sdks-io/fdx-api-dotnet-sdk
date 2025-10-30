
# Payment Generic Account Entity 1

Destination account details

*This model accepts additional fields of type object.*

## Structure

`PaymentGenericAccountEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountNumber` | `string` | Optional | Unique identifier of the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | Account type |
| `Name` | `string` | Optional | Account name |
| `CurrencyCode` | [`Iso4217CurrencyCode?`](../../doc/models/iso-4217-currency-code.md) | Optional | ISO 4217 currency code |
| `Id` | [`PaymentGenericAccountEntity1Id`](../../doc/models/containers/payment-generic-account-entity-1-id.md) | Optional | This is a container for any-of cases. |
| `Branch` | [`BranchEntity1`](../../doc/models/branch-entity-1.md) | Optional | Branch details associated with this account |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountNumber": "accountNumber2",
  "accountType": "LIFEINCOMEFUND",
  "name": "name4",
  "currencyCode": "TJS",
  "id": {
    "iban2007Id": "iban2007Id4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

