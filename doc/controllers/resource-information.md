# Resource Information

```csharp
ResourceInformationController resourceInformationController = client.ResourceInformationController;
```

## Class Name

`ResourceInformationController`

## Methods

* [Get Resources](../../doc/controllers/resource-information.md#get-resources)
* [Get Resource](../../doc/controllers/resource-information.md#get-resource)


# Get Resources

Retrieve all the resources

```csharp
GetResourcesAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.ResultType? resultType = Models.ResultType.Lightweight,
    string offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `resultType` | [`ResultType?`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType.lightweight` |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResourceListEntity](../../doc/models/resource-list-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
ResultType? resultType = ResultType.Lightweight;
try
{
    ApiResponse<ResourceListEntity> result = await resourceInformationController.GetResourcesAsync(
        xFapiInteractionId,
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


# Get Resource

Retrieve the details of the identified resource

```csharp
GetResourceAsync(
    string resourceId,
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceId` | `string` | Template, Required | Specific resourceId for which to retrieve details<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResourceEntity](../../doc/models/resource-entity.md).

## Example Usage

```csharp
string resourceId = "resourceId0";
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<ResourceEntity> result = await resourceInformationController.GetResourceAsync(
        resourceId,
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
| 404 | Resource with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

