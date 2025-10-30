
# Domicile Entity

The country and region of the business customer's location

*This model accepts additional fields of type object.*

## Structure

`DomicileEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Region` | `string` | Optional | Country sub-division; state or province or territory<br><br>**Constraints**: *Maximum Length*: `64` |
| `Country` | [`Iso3166CountryCode2?`](../../doc/models/iso-3166-country-code-2.md) | Optional | ISO 3166 Country Code |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "region": "region2",
  "country": "IE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

