
# State Tax Withholding 2

Amount of state income tax withheld

*This model accepts additional fields of type object.*

## Structure

`StateTaxWithholding2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TaxWithheld` | `double?` | Optional | Amount of state income tax withheld |
| `TaxId` | `string` | Optional | Filer's state tax id |
| `Income` | `double?` | Optional | Income amount for state tax purposes |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "taxWithheld": 252.7,
  "taxId": "taxId2",
  "income": 67.64,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

