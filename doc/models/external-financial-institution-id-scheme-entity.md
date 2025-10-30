
# External Financial Institution Id Scheme Entity

External financial institution identification scheme

*This model accepts additional fields of type object.*

## Structure

`ExternalFinancialInstitutionIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdCode` | `string` | Optional | Identification code<br><br>**Constraints**: *Maximum Length*: `256` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "idCode": "idCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

