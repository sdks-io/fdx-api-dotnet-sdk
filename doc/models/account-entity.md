
# Account Entity

An abstract account entity that concrete account entities extend

*This model accepts additional fields of type object.*

## Structure

`AccountEntity`

## Inherits From

[`AccountDescriptorEntity`](../../doc/models/account-descriptor-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ParentAccountId` | `string` | Optional | Long-term persistent identity of the parent account. This is used to group accounts<br><br>**Constraints**: *Maximum Length*: `256` |
| `LineOfBusiness` | `string` | Optional | The line of business, such as consumer, consumer joint, small business, corporate, etc. |
| `RoutingTransitNumber` | `string` | Optional | The routing transit number (RTN) associated with the account number at the owning institution. This also serves as the 3-digit Institution (FID) and 5-digit Transit numbers for Canadian institutions, including leading zeroes |
| `BalanceType` | [`BalanceType2?`](../../doc/models/balance-type-2.md) | Optional | ASSET (positive transaction amount increases balance), LIABILITY (positive transaction amount decreases balance) |
| `Contact` | [`AccountContactEntity2`](../../doc/models/account-contact-entity-2.md) | Optional | Contact information associated with this account |
| `InterestRate` | `double?` | Optional | Interest Rate of Account |
| `InterestRateType` | [`InterestRateType2?`](../../doc/models/interest-rate-type-2.md) | Optional | FIXED or VARIABLE |
| `InterestRateAsOf` | `DateTime?` | Optional | Date of account's interest rate |
| `PriorInterestRate` | `double?` | Optional | Previous Interest Rate of Account |
| `InterestRateIndex` | `string` | Optional | Variable rate index name such as EONIA, EURIBOR, EURREPO, FEFUND, LIBOR, PRIME, SOFR, SONIA, etc. |
| `EarlyPenaltyFlag` | `bool?` | Optional | Flag that indicates if there is an early penalty for withdrawal/payoff |
| `TransferIn` | `bool?` | Optional | Account is eligible for incoming transfers |
| `TransferOut` | `bool?` | Optional | Account is eligible for outgoing transfers |
| `BillPayStatus` | [`AccountBillPayStatus2?`](../../doc/models/account-bill-pay-status-2.md) | Optional | Defines account's ability to participate in bill payments |
| `MicrNumber` | `string` | Optional | MICR Number<br><br>**Constraints**: *Maximum Length*: `64` |
| `LastActivityDate` | `DateTime?` | Optional | Date that last transaction occurred on account |
| `RewardProgramId` | `string` | Optional | Long-term persistent identity of rewards program associated with this account<br><br>**Constraints**: *Maximum Length*: `256` |
| `TransactionsIncluded` | `bool?` | Optional | Default is false. If present and true, a call to retrieve transactions will not return any further details about this account. This is an optimization that allows an FDX API server to return transactions and account details in a single call |
| `Domicile` | [`DomicileEntity1`](../../doc/models/domicile-entity-1.md) | Optional | The country and region of the account's legal jurisdiction |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountOpenDate": "2021-07-15",
  "accountCloseDate": "2021-07-15",
  "interestRateAsOf": "07/15/2021 14:46:41",
  "lastActivityDate": "2021-07-15",
  "accountCategory": "Account entity",
  "accountId": "accountId6",
  "error": {
    "code": "code2",
    "message": "message4",
    "debugMessage": "debugMessage4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "accountType": "SPECIFIEDPENSIONPLAN",
  "accountNumber": "accountNumber6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "parentAccountId": "parentAccountId8",
  "lineOfBusiness": "lineOfBusiness8",
  "routingTransitNumber": "routingTransitNumber0",
  "balanceType": "ASSET",
  "contact": {
    "emails": [
      "emails1",
      "emails2",
      "emails3"
    ],
    "addresses": [
      {
        "line1": "line16",
        "line2": "line28",
        "line3": "line36",
        "city": "city4",
        "region": "region0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "line1": "line16",
        "line2": "line28",
        "line3": "line36",
        "city": "city4",
        "region": "region0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "line1": "line16",
        "line2": "line28",
        "line3": "line36",
        "city": "city4",
        "region": "region0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "telephones": [
      {
        "type": "FAX",
        "country": "country0",
        "number": "number4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "type": "FAX",
        "country": "country0",
        "number": "number4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "holders": [
      {
        "emails": [
          "emails5",
          "emails6"
        ],
        "addresses": [
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "telephones": [
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "dateOfBirth": "2016-03-13",
        "taxId": "taxId2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "emails": [
          "emails5",
          "emails6"
        ],
        "addresses": [
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          {
            "line1": "line16",
            "line2": "line28",
            "line3": "line36",
            "city": "city4",
            "region": "region0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "telephones": [
          {
            "type": "FAX",
            "country": "country0",
            "number": "number4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "dateOfBirth": "2016-03-13",
        "taxId": "taxId2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

