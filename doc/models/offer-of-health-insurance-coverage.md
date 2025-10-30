
# Offer of Health Insurance Coverage

Health insurance coverage offer for part II of IRS Form 1095-C

*This model accepts additional fields of type object.*

## Structure

`OfferOfHealthInsuranceCoverage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CoverageCode` | `string` | Optional | Offer of Coverage (enter required code) |
| `RequiredContribution` | `double?` | Optional | Employee required contribution |
| `Section4980HCode` | `string` | Optional | Section 4980H Safe Harbor and Other Relief (enter code) |
| `PostalCode` | `string` | Optional | Box 17, ZIP Code<br><br>**Constraints**: *Maximum Length*: `10` |
| `Month` | [`CoverageMonth1?`](../../doc/models/coverage-month-1.md) | Optional | Month |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "coverageCode": "coverageCode8",
  "requiredContribution": 234.32,
  "section4980HCode": "section4980HCode4",
  "postalCode": "postalCode2",
  "month": "NOVEMBER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

