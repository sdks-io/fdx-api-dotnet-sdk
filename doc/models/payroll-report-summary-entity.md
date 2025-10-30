
# Payroll Report Summary Entity

The list of payroll reports for an employee

*This model accepts additional fields of type object.*

## Structure

`PayrollReportSummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportId` | `string` | Required | The report identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `ReportType` | [`PayrollReportType1`](../../doc/models/payroll-report-type-1.md) | Required | The type of report |
| `GenerationDate` | `DateTime` | Required | The generation date of the report |
| `DataAsOf` | `DateTime?` | Optional | The data in the report is as of this date. |
| `EmployeeId` | `string` | Optional | Provider's long-term persistent id for the employee<br><br>**Constraints**: *Maximum Length*: `256` |
| `EmployeeName` | [`IndividualName`](../../doc/models/individual-name.md) | Required | Employee's full name |
| `EmployerId` | `string` | Optional | The employer for this report<br><br>**Constraints**: *Maximum Length*: `256` |
| `EmployerName` | [`BusinessName`](../../doc/models/business-name.md) | Required | The employer's name |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve this payroll report, or to invoke related APIs |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "reportId": "reportId8",
  "reportType": "VOE",
  "generationDate": "2021-07-15",
  "dataAsOf": "2021-07-15",
  "employeeName": {
    "first": "first4",
    "middle": "middle4",
    "last": "last2",
    "suffix": "suffix2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "employerName": {
    "name1": "name14",
    "name2": "name28",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "employeeId": "employeeId6",
  "employerId": "employerId2",
  "links": [
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

