
# Health Insurance Marketplace Covered Individual

Used on Form 1095-A Part II

*This model accepts additional fields of type object.*

## Structure

`HealthInsuranceMarketplaceCoveredIndividual`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Covered individual name |
| `Tin` | `string` | Optional | Covered individual SSN |
| `DateOfBirth` | `DateTime?` | Optional | Covered individual date of birth |
| `PolicyStartDate` | `DateTime?` | Optional | Coverage start date |
| `PolicyTerminationDate` | `DateTime?` | Optional | Coverage termination date |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "policyStartDate": "2021-07-15",
  "policyTerminationDate": "2021-07-15",
  "name": "name2",
  "tin": "tin8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

