
# Payment Amounts 1

Year-to-date pay for current year and total annual pay for previous years

*This model accepts additional fields of type object.*

## Structure

`PaymentAmounts1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Year` | `int` | Required | The year in which this income was earned |
| `GrossPay` | [`PaymentAmounts2`](../../doc/models/payment-amounts-2.md) | Required | Gross pay for covered period |
| `NetPay` | [`MonetaryAmount6`](../../doc/models/monetary-amount-6.md) | Optional | Net pay for covered period |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "year": 86,
  "grossPay": {
    "total": {
      "amount": 71.32,
      "currency": "DOP",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "base": {
      "amount": 221.48,
      "currency": "TJS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "bonus": {
      "amount": 28.78,
      "currency": "MMK",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "commission": {
      "amount": 19.08,
      "currency": "ISK",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "overtime": {
      "amount": 44.08,
      "currency": "XTS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "otherEarnings": [
      {
        "amount": 117.02,
        "currency": "MDL",
        "name": "name0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "amount": 117.02,
        "currency": "MDL",
        "name": "name0",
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
  },
  "netPay": {
    "amount": 9.88,
    "currency": "BBD",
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

