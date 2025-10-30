
# Generic Financial Institution Id Entity

Generic financial institution identifier entity

*This model accepts additional fields of type object.*

## Structure

`GenericFinancialInstitutionIdEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FiId` | `string` | Optional | Financial institution identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `IssuerName` | `string` | Optional | Issuer name |
| `IdScheme` | [`GenericFinancialInstitutionIdEntityIdScheme`](../../doc/models/containers/generic-financial-institution-id-entity-id-scheme.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "fiId": "fiId4",
  "issuerName": "issuerName0",
  "idScheme": {
    "idCode": "idCode6",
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

