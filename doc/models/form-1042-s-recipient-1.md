
# Form 1042 S Recipient 1

Boxes 13a-j, 13l, Recipient for Form 1042-S

*This model accepts additional fields of type object.*

## Structure

`Form1042SRecipient1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tin` | `string` | Optional | Issuer or recipient Tax Identification Number. Usually EIN for issuer and SSN for recipient |
| `PartyType` | [`TaxPartyType2?`](../../doc/models/tax-party-type-2.md) | Optional | Type of issuer or recipient legal entity, as "BUSINESS" or "INDIVIDUAL". Commonly BUSINESS for issuer and INDIVIDUAL for recipient |
| `IndividualName` | [`IndividualName`](../../doc/models/individual-name.md) | Optional | Individual issuer or recipient name |
| `BusinessName` | [`BusinessName`](../../doc/models/business-name.md) | Optional | Business issuer or recipient name |
| `Address` | [`Address`](../../doc/models/address.md) | Optional | Issuer or recipient address |
| `Phone` | [`TelephoneNumberPlusExtension`](../../doc/models/telephone-number-plus-extension.md) | Optional | Issuer or recipient telephone number |
| `Email` | `string` | Optional | Issuer or recipient email address. (Additional information, not part of IRS forms) |
| `Ch3StatusCode` | `string` | Optional | Ch. 3 status code,<br><br>* Box 12b, Withholding Agent,<br>* Box 13f, Recipient,<br>* Box 15b, Intermediary or flow-through entity,<br>* Box 16d, Payer |
| `Ch4StatusCode` | `string` | Optional | Ch. 4 status code,<br><br>* Box 12c, Withholding Agent,<br>* Box 13g, Recipient,<br>* Box 15c, Intermediary or flow-through entity,<br>* Box 16e, Payer |
| `Giin` | `string` | Optional | Agent's Global Intermediary Identification Number (GIIN),<br><br>* Box 12e, Withholding Agent,<br>* Box 13h, Recipient,<br>* Box 15e, Intermediary or flow-through entity,<br>* Box 16c, Payer |
| `ForeignTin` | `string` | Optional | Foreign tax identification number, if any,<br><br>* Box 12g, Withholding Agent,<br>* Box 13i, Recipient,<br>* Box 15g, Intermediary or flow-through entity |
| `LobCode` | `string` | Optional | Box 13j, Recipient's LOB code, if any |
| `DateOfBirth` | `DateTime?` | Optional | Box 13l, Recipient's date of birth |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "tin": "tin0",
  "partyType": "BUSINESS",
  "individualName": {
    "first": "first0",
    "middle": "middle0",
    "last": "last4",
    "suffix": "suffix4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "businessName": {
    "name1": "name18",
    "name2": "name22",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "address": {
    "line1": "line18",
    "line2": "line20",
    "line3": "line38",
    "city": "city6",
    "region": "region2",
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

