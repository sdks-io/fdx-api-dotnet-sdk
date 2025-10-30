# Payroll Information

```csharp
PayrollInformationController payrollInformationController = client.PayrollInformationController;
```

## Class Name

`PayrollInformationController`

## Methods

* [Get Payroll Reports](../../doc/controllers/payroll-information.md#get-payroll-reports)
* [Get Payroll Report](../../doc/controllers/payroll-information.md#get-payroll-report)


# Get Payroll Reports

Search for the employee's latest payroll report

```csharp
GetPayrollReportsAsync(
    Guid xFapiInteractionId,
    Models.PayrollReportType reportType,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.ResultType? resultType = Models.ResultType.Lightweight)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `reportType` | [`PayrollReportType`](../../doc/models/payroll-report-type.md) | Query, Required | Whether to retrieve Verification of Employment ("VOE") or Verification of Income and Employment ("VOIE") reports |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `resultType` | [`ResultType?`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType.lightweight` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayrollReportListEntity](../../doc/models/payroll-report-list-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
PayrollReportType reportType = PayrollReportType.Voe;
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
ResultType? resultType = ResultType.Lightweight;
try
{
    ApiResponse<PayrollReportListEntity> result = await payrollInformationController.GetPayrollReportsAsync(
        xFapiInteractionId,
        reportType,
        fdxApiActorType,
        resultType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Data not found for request parameters | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Payroll Report

Retrieve the employee's specified payroll report

```csharp
GetPayrollReportAsync(
    string reportId,
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportId` | `string` | Template, Required | Specific reportId to retrieve<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayrollReportEntity](../../doc/models/payroll-report-entity.md).

## Example Usage

```csharp
string reportId = "reportId6";
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PayrollReportEntity> result = await payrollInformationController.GetPayrollReportAsync(
        reportId,
        xFapiInteractionId,
        fdxApiActorType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Required input data not sent | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Payroll Report with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

