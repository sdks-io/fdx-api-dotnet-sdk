
# Timeframe Based Limits for a Payment Network 2

The transfer limits for the current month

*This model accepts additional fields of type object.*

## Structure

`TimeframeBasedLimitsForAPaymentNetwork2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResetsOn` | `DateTime?` | Optional | Date/time at which this timeframe will reset next |
| `TransferMaxAmount` | `double?` | Optional | Maximum limit of funds that can be transferred to/from the account in this timeframe |
| `TransferRemainingAmount` | `double?` | Optional | Remaining value of the maximum limit of funds that can be transferred to/from the account in this timeframe |
| `MaxOccurrence` | `int?` | Optional | Maximum number of transfers that can be made in this direction for this timeframe |
| `RemainingOccurrence` | `int?` | Optional | Remaining number of transfers that can be made in this direction for this timeframe |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "resetsOn": "2016-03-13T12:52:32.123Z",
  "transferMaxAmount": 149.52,
  "transferRemainingAmount": 240.98,
  "maxOccurrence": 194,
  "remainingOccurrence": 72,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

