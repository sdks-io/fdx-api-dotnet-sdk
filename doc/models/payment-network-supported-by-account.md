
# Payment Network Supported by Account

This provides details required to execute a transaction against the account within the payment network

*This model accepts additional fields of type object.*

## Structure

`PaymentNetworkSupportedByAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankId` | `string` | Optional | Bank identifier used by the payment network. Typically the 9-digit routing transit number (RTN) associated with the account number at a US institution, or the 3-digit Institution (FID) and 5-digit Transit numbers for Canadian institutions, including leading zeroes |
| `Identifier` | `string` | Optional | The number used to identify the account within the payment network. If identifierType is ACCOUNT_NUMBER, this is the account number; if identifierType is TOKENIZED_ACCOUNT_NUMBER, this is a tokenized account number |
| `IdentifierType` | [`PaymentNetworkIdentifierType3?`](../../doc/models/payment-network-identifier-type-3.md) | Optional | Type of identifier, ACCOUNT_NUMBER or TOKENIZED_ACCOUNT_NUMBER |
| `Type` | [`PaymentNetworkType2?`](../../doc/models/payment-network-type-2.md) | Optional | Type of Canadian or U.S. payment network, CA_ACSS, CA_LVTS, US_ACH, US_CHIPS, US_FEDWIRE, US_RTP |
| `TransferIn` | `bool?` | Optional | Can transfer funds to the account using this information |
| `TransferOut` | `bool?` | Optional | Can transfer funds from the account using this information |
| `SupportsRequestForPayment` | `bool?` | Optional | Can receive Request for Payments |
| `TransferLimits` | [`IncomingAndOutgoingTransferLimits2`](../../doc/models/incoming-and-outgoing-transfer-limits-2.md) | Optional | The amount limits for transfers |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bankId": "bankId0",
  "identifier": "identifier2",
  "identifierType": "ACCOUNT_NUMBER",
  "type": "US_CHIPS",
  "transferIn": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

