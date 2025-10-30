
# Health Insurance Covered Individual

Used on Form 1095-B Part IV and Form 1095-C Part III

*This model accepts additional fields of type object.*

## Structure

`HealthInsuranceCoveredIndividual`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | [`IndividualName`](../../doc/models/individual-name.md) | Optional | Name of responsible individual |
| `Tin` | `string` | Optional | Social security number or other TIN |
| `DateOfBirth` | `DateTime?` | Optional | Date of birth |
| `CoveredAll12Months` | `bool?` | Optional | Covered all 12 months |
| `CoveredMonths` | [`List<MonthAbbreviation>`](../../doc/models/month-abbreviation.md) | Optional | Months covered |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "name": {
    "first": "first6",
    "middle": "middle6",
    "last": "last0",
    "suffix": "suffix0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "tin": "tin4",
  "coveredAll12Months": false,
  "coveredMonths": [
    "FEB",
    "MAR"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

