
# Proprietary Account Id Scheme Entity

Proprietary account identification scheme, as per ISO 20022 v1.

*This model accepts additional fields of type object.*

## Structure

`ProprietaryAccountIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProprietaryName` | `string` | Optional | This property is related to the name of the identification scheme,<br>in the proprietary system, as per ISO 20022 v1. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "proprietaryName": "proprietaryName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

