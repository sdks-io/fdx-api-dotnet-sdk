
# Iban 2007 Identifier Entity

IBAN 2007 account identifier

*This model accepts additional fields of type object.*

## Structure

`Iban2007IdentifierEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Iban2007Id` | `string` | Optional | Value of the account identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "iban2007Id": "iban2007Id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

