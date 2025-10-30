
# Local Tax Withholding

Income in a locality and its tax withholding

*This model accepts additional fields of type object.*

## Structure

`LocalTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TaxWithheld` | `double?` | Optional | Amount of local income tax withheld |
| `LocalityName` | `string` | Optional | Locality name |
| `Income` | `double?` | Optional | Income amount for local tax purposes |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "taxWithheld": 97.82,
  "localityName": "localityName0",
  "income": 162.16,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

