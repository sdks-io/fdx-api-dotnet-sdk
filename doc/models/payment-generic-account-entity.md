
# Payment Generic Account Entity

Payment Generic Account information

*This model accepts additional fields of type object.*

## Structure

`PaymentGenericAccountEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountNumber` | `string` | Optional | Unique identifier of the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | Account type |
| `Name` | `string` | Optional | Account name |
| `CurrencyCode` | [`Iso4217CurrencyCode?`](../../doc/models/iso-4217-currency-code.md) | Optional | ISO 4217 currency code |
| `Id` | [`PaymentGenericAccountEntityId`](../../doc/models/containers/payment-generic-account-entity-id.md) | Optional | This is a container for any-of cases. |
| `Branch` | [`BranchEntity1`](../../doc/models/branch-entity-1.md) | Optional | Branch details associated with this account |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountNumber": "accountNumber0",
  "accountType": "SPECIFIEDPENSIONPLAN",
  "name": "name2",
  "currencyCode": "PGK",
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

