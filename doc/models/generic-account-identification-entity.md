
# Generic Account Identification Entity

Generic account identifier entity

*This model accepts additional fields of type object.*

## Structure

`GenericAccountIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Optional | Account identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `IssuerName` | `string` | Optional | Name of the issuer |
| `IdScheme` | [`GenericAccountIdentificationEntityIdScheme`](../../doc/models/containers/generic-account-identification-entity-id-scheme.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountId": "accountId4",
  "issuerName": "issuerName8",
  "idScheme": {
    "idCode": "idCode2",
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

