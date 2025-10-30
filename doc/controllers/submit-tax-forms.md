# Submit Tax Forms

```csharp
SubmitTaxFormsController submitTaxFormsController = client.SubmitTaxFormsController;
```

## Class Name

`SubmitTaxFormsController`

## Methods

* [Create Tax Form](../../doc/controllers/submit-tax-forms.md#create-tax-form)
* [Update Tax Form](../../doc/controllers/submit-tax-forms.md#update-tax-form)


# Create Tax Form

Submit the data for a specific tax document

```csharp
CreateTaxFormAsync(
    string authorization,
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.TaxStatement1 body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TaxStatement1`](../../doc/models/tax-statement-1.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TaxStatement2](../../doc/models/tax-statement-2.md).

## Example Usage

```csharp
string authorization = "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw";
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
TaxStatement1 body = new TaxStatement1
{
    TaxYear = 2023,
};

try
{
    ApiResponse<TaxStatement2> result = await submitTaxFormsController.CreateTaxFormAsync(
        authorization,
        xFapiInteractionId,
        fdxApiActorType,
        body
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
| 400 | Tax Form type is not supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Update Tax Form

Update tax document. Allows you to upload and replace binaries or json document

```csharp
UpdateTaxFormAsync(
    string taxFormId,
    string authorization,
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.TaxStatement6 body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxFormId` | `string` | Template, Required | The unique ID for this tax form or tax statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `authorization` | `string` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TaxStatement6`](../../doc/models/tax-statement-6.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string taxFormId = "taxFormId2";
string authorization = "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw";
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
TaxStatement6 body = new TaxStatement6
{
    TaxYear = 2023,
};

try
{
    await submitTaxFormsController.UpdateTaxFormAsync(
        taxFormId,
        authorization,
        xFapiInteractionId,
        fdxApiActorType,
        body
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
| 415 | Server does not support the content type uploaded | [`ErrorException`](../../doc/models/error-exception.md) |

