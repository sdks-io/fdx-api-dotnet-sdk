
# Government Issued Party Identification Entity

Government issued identification document that is used to uniquely
identify a person or business

*This model accepts additional fields of type object.*

## Structure

`GovernmentIssuedPartyIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdNumber` | `string` | Optional | Identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `IssuedDate` | `string` | Optional | Issued date |
| `ExpiryDate` | `string` | Optional | Expiry date |
| `Type` | [`GovernmentIssuedIdType2?`](../../doc/models/government-issued-id-type-2.md) | Optional | Type of the identification |
| `IssuingCountryName` | `string` | Optional | Name of the issuing country |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "idNumber": "idNumber2",
  "issuedDate": "issuedDate4",
  "expiryDate": "expiryDate4",
  "type": "DRIVERLICENSE",
  "issuingCountryName": "issuingCountryName0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

