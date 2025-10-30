
# External Account Id Scheme Entity

External account identification scheme

*This model accepts additional fields of type object.*

## Structure

`ExternalAccountIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdCode` | `string` | Optional | Identification code<br><br>**Constraints**: *Maximum Length*: `256` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "idCode": "idCode2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

