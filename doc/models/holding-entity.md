
# Holding Entity

A holding in an investment account

*This model accepts additional fields of type object.*

## Structure

`HoldingEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HoldingId` | `string` | Optional | Long term persistent identity of the holding<br><br>**Constraints**: *Maximum Length*: `256` |
| `SecurityIds` | [`List<SecurityIdEntity>`](../../doc/models/security-id-entity.md) | Optional | Unique identifiers for the security |
| `HoldingName` | `string` | Optional | Holding name or security name |
| `HoldingType` | [`HoldingType2?`](../../doc/models/holding-type-2.md) | Optional | ANNUITY, BOND, CD, DIGITALASSET, MUTUALFUND, OPTION, OTHER, STOCK |
| `HoldingSubType` | [`HoldingSubType2?`](../../doc/models/holding-sub-type-2.md) | Optional | MONEYMARKET, CASH |
| `PositionType` | [`PositionType1?`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `HeldInAccount` | [`HeldInAccount2?`](../../doc/models/held-in-account-2.md) | Optional | Sub-account CASH, MARGIN, SHORT, OTHER |
| `Description` | `string` | Optional | The description of the holding |
| `Symbol` | `string` | Optional | Ticker / Market symbol |
| `OriginalPurchaseDate` | `DateTime?` | Optional | Date of original purchase |
| `PurchasedPrice` | `double?` | Optional | Price of holding at the time of purchase |
| `CurrentAmortizationFactor` | `double?` | Optional | Ranges from 0.0 - 1.0 indicates the adjustment to the calculation of the market value. 'currentUnitPrice * quantity * currentAmortizationFactor =  marketValue'<br><br>**Default**: `1`<br><br>**Constraints**: `>= 0`, `<= 1` |
| `CurrentUnitPrice` | `double?` | Optional | Current unit price |
| `ChangeInPrice` | `double?` | Optional | Change in current price compared to previous day's close |
| `CurrentUnitPriceDate` | `DateTime?` | Optional | Current unit price as of date |
| `Units` | `double?` | Optional | Required for stock, mutual funds. Number of shares (with decimals) |
| `MarketValue` | `double?` | Optional | Market value at the time of data retrieved |
| `FaceValue` | `double?` | Optional | Required for bonds. Face value at the time of data retrieved |
| `AverageCost` | `bool?` | Optional | Cost is average of all purchases for holding |
| `CashAccount` | `bool?` | Optional | If true, indicates that this holding is used to maintain proceeds from sales, dividends, and other cash postings to the investment account |
| `Rate` | `double?` | Optional | For CDs, bonds, and other rate based holdings |
| `ExpirationDate` | `DateTime?` | Optional | For CDs, bonds, and other time-based holdings |
| `Inv401KSource` | [`Investment401KSourceType4?`](../../doc/models/investment-401-k-source-type-4.md) | Optional | Source for money for this security. One of PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST |
| `Currency` | [`CurrencyEntity1`](../../doc/models/currency-entity-1.md) | Optional | Currency information if it is different from Account entity |
| `AssetClasses` | [`List<PortionEntity>`](../../doc/models/portion-entity.md) | Optional | Percent breakdown by asset class |
| `FiAssetClasses` | [`List<FiPortionEntity>`](../../doc/models/fi-portion-entity.md) | Optional | Percent breakdown by FI-specific asset class percentage breakdown |
| `FiAttributes` | [`List<FiAttributeEntity>`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `TaxLots` | [`List<TaxLotEntity>`](../../doc/models/tax-lot-entity.md) | Optional | Breakdown by tax lot |
| `DigitalUnits` | `string` | Optional | Specify units to full precision with unlimited digits after decimal point |
| `Security` | [`HoldingEntitySecurity`](../../doc/models/containers/holding-entity-security.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "originalPurchaseDate": "2021-07-15",
  "currentAmortizationFactor": 1,
  "currentUnitPriceDate": "2021-07-15",
  "expirationDate": "2021-07-15",
  "holdingId": "holdingId0",
  "securityIds": [
    {
      "id": "id6",
      "idType": "CINS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "holdingName": "holdingName6",
  "holdingType": "ANNUITY",
  "holdingSubType": "CASH",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

