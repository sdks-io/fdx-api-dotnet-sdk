
# Contribution Entity

Contribution information to an investment account

*This model accepts additional fields of type object.*

## Structure

`ContributionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SecurityId` | `string` | Optional | Unique identifier of security |
| `SecurityIdType` | [`SecurityIdType1?`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `EmployerMatchPercentage` | `double?` | Optional | Employer contribution match percentage |
| `EmployerMatchAmount` | `double?` | Optional | Employer contribution match amount |
| `EmployeePreTaxAmount` | `double?` | Optional | Employee pre-tax contribution amount |
| `EmployeePreTaxPercentage` | `double?` | Optional | Employee pre-tax contribution percentage |
| `EmployeeAfterTaxAmount` | `double?` | Optional | Employee after tax contribution amount |
| `EmployeeAfterTaxPercentage` | `double?` | Optional | Employee after tax contribution percentage |
| `EmployeeDeferPreTaxAmount` | `double?` | Optional | Employee defer pre-tax contribution match amount |
| `EmployeeDeferPreTaxPercentage` | `double?` | Optional | Employee defer pre-tax contribution match percentage |
| `EmployeeYearToDate` | `double?` | Optional | Employee total year to date contribution |
| `EmployerYearToDate` | `double?` | Optional | Employer total year to date contribution |
| `RolloverContributionPercentage` | `double?` | Optional | Rollover contribution percentage |
| `RolloverContributionAmount` | `double?` | Optional | Rollover contribution Amount |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "securityId": "securityId8",
  "securityIdType": "SEDOL",
  "employerMatchPercentage": 180.34,
  "employerMatchAmount": 0.1,
  "employeePreTaxAmount": 11.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

