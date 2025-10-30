
# Investment Balance Entity

A point-in-time balance of the investment account

*This model accepts additional fields of type object.*

## Structure

`InvestmentBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BalanceName` | `string` | Optional | Name of the balance |
| `BalanceDescription` | `string` | Optional | Description of balance |
| `BalanceType` | [`InvestmentBalanceType2?`](../../doc/models/investment-balance-type-2.md) | Optional | AMOUNT, PERCENTAGE |
| `BalanceValue` | `double?` | Optional | Value of named balance |
| `BalanceDate` | `DateTime?` | Optional | Date as of this balance |
| `Currency` | [`CurrencyEntity2`](../../doc/models/currency-entity-2.md) | Optional | Currency if different from that of account |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "balanceDate": "2021-07-15",
  "balanceName": "balanceName0",
  "balanceDescription": "balanceDescription4",
  "balanceType": "AMOUNT",
  "balanceValue": 27.2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

