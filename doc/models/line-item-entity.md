
# Line Item Entity

A line item within a transaction

*This model accepts additional fields of type object.*

## Structure

`LineItemEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Optional | The description of the line item |
| `Amount` | `double?` | Optional | The amount of money attributable to this line item |
| `CheckNumber` | `int?` | Optional | Check number |
| `Memo` | `string` | Optional | Secondary item description<br><br>**Constraints**: *Maximum Length*: `255` |
| `Reference` | `string` | Optional | A reference number |
| `ImageIds` | `List<string>` | Optional | Array of image identifiers (unique to transaction) used to retrieve images of check or transaction receipt |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Transaction) used to retrieve images of checks or transaction receipts, or invoke other APIs |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description4",
  "amount": 66.76,
  "checkNumber": 104,
  "memo": "memo8",
  "reference": "reference0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

