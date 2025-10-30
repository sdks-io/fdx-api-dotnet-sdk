
# Open Order Entity

An open investment transaction order

*This model accepts additional fields of type object.*

## Structure

`OpenOrderEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrderId` | `string` | Optional | Long-term persistent identity of the order. Id for this order transaction<br><br>**Constraints**: *Maximum Length*: `256` |
| `SecurityId` | `string` | Optional | Unique identifier of security |
| `SecurityIdType` | [`SecurityIdType1?`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `Symbol` | `string` | Optional | Market symbol |
| `Description` | `string` | Optional | Description of order |
| `Units` | `double?` | Optional | Number of units (shares or bonds etc.) |
| `OrderType` | [`OrderType2?`](../../doc/models/order-type-2.md) | Optional | Type of order. One of BUY, SELL, BUYTOCOVER, BUYTOOPEN, SELLTOCOVER, SELLTOOPEN,  SELLSHORT, SELLCLOSE |
| `OrderDate` | `DateTime?` | Optional | Order date |
| `UnitPrice` | `double?` | Optional | Unit price |
| `UnitType` | [`UnitType3?`](../../doc/models/unit-type-3.md) | Optional | Type of unit. One of SHARES, CURRENCY |
| `OrderDuration` | [`OrderDuration2?`](../../doc/models/order-duration-2.md) | Optional | This order is good for DAY, GOODTILLCANCEL, IMMEDIATE |
| `SubAccount` | [`SubAccountType4?`](../../doc/models/sub-account-type-4.md) | Optional | CASH, MARGIN, SHORT, OTHER |
| `LimitPrice` | `double?` | Optional | Limit price |
| `StopPrice` | `double?` | Optional | Stop price |
| `Inv401KSource` | [`Investment401KSourceType1?`](../../doc/models/investment-401-k-source-type-1.md) | Optional | For 401(k) accounts, source of money for this order. PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST. Default if not present is OTHERNONVEST |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "orderDate": "2021-07-15",
  "orderId": "orderId6",
  "securityId": "securityId8",
  "securityIdType": "SEDOL",
  "symbol": "symbol2",
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

