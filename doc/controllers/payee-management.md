# Payee Management

```csharp
PayeeManagementController payeeManagementController = client.PayeeManagementController;
```

## Class Name

`PayeeManagementController`

## Methods

* [Search for Payees](../../doc/controllers/payee-management.md#search-for-payees)
* [Create Payee](../../doc/controllers/payee-management.md#create-payee)
* [Get Payee](../../doc/controllers/payee-management.md#get-payee)
* [Update Payee](../../doc/controllers/payee-management.md#update-payee)
* [Delete Payee](../../doc/controllers/payee-management.md#delete-payee)


# Search for Payees

Search for payees

```csharp
SearchForPayeesAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    string updatedSince = null,
    string offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `updatedSince` | `string` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayeesEntity](../../doc/models/payees-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PayeesEntity> result = await payeeManagementController.SearchForPayeesAsync(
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

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextOffset": "next-offset-123-xyz",
    "prevOffset": "prev-offset-456-abc",
    "totalElements": 100
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/payees?offset=next-offset-123-xyz"
    },
    "prev": {
      "href": "/payees?offset=prev-offset-456-abc"
    },
    "updates": {
      "href": "/payees?updatedSince=next-update-id-456-krl"
    }
  },
  "payees": [
    {
      "merchant": {
        "displayName": "My Cell Phone Biller",
        "name": {
          "company": "US Cellular"
        },
        "address": {
          "line1": "10 Cellular way",
          "city": "New York",
          "region": "NY",
          "postalCode": "10001"
        },
        "phone": {
          "type": "CELL",
          "country": "+1",
          "number": "2013329944"
        },
        "payeeId": "payee-1001",
        "merchantAccountIds": [
          "999900008888"
        ],
        "status": "ACTIVE",
        "expiresTimestamp": "2025-03-15T13:29:19+0000"
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Data not found for request parameters | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Create Payee

Create a payee

```csharp
CreatePayeeAsync(
    Guid xFapiInteractionId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PayeeForUpdateEntity1 body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PayeeForUpdateEntity1`](../../doc/models/payee-for-update-entity-1.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayeeEntity](../../doc/models/payee-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string idempotencyKey = "idempotency-key4";
PayeeForUpdateEntity1 body = new PayeeForUpdateEntity1
{
    Merchant = new MerchantForUpdateEntity1
    {
        DisplayName = "My Cell Phone Biller",
        Name = new CustomerNameEntity
        {
            First = "Junie",
            Middle = "B",
            Last = "Jones",
            Suffix = "Jr",
            Prefix = "Ms",
            Company = "US Cellular",
        },
        Address = new DeliveryAddress1
        {
            Line1 = "10 Cellular way",
            City = "New York",
            Region = "NY",
            PostalCode = "10001",
        },
        Phone = new TelephoneNumber
        {
            Type = TelephoneNumberType.Business,
            Country = "+1",
            Number = "2013329944",
        },
        MerchantAccountIds = new List<string>
        {
            "999900008888",
        },
    },
};

try
{
    ApiResponse<PayeeEntity> result = await payeeManagementController.CreatePayeeAsync(
        xFapiInteractionId,
        idempotencyKey,
        null,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "merchant": {
    "displayName": "My Cell Phone Biller",
    "name": {
      "company": "US Cellular"
    },
    "address": {
      "line1": "10 Cellular way",
      "city": "New York",
      "region": "NY",
      "postalCode": "10001"
    },
    "phone": {
      "type": "CELL",
      "country": "+1",
      "number": "2013329944"
    },
    "payeeId": "payee-1001",
    "merchantAccountIds": [
      "999900008888"
    ],
    "status": "ACTIVE",
    "expiresTimestamp": "2025-03-15T13:29:19+0000"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 409 | Duplicate Request | [`PayeeEntityErrorException`](../../doc/models/payee-entity-error-exception.md) |


# Get Payee

Get a payee

```csharp
GetPayeeAsync(
    Guid xFapiInteractionId,
    string payeeId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `payeeId` | `string` | Template, Required | Payee Identifier. Uniquely identifies a payee<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayeeEntity](../../doc/models/payee-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string payeeId = "payeeId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PayeeEntity> result = await payeeManagementController.GetPayeeAsync(
        xFapiInteractionId,
        payeeId,
        fdxApiActorType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "merchant": {
    "displayName": "My Cell Phone Biller",
    "name": {
      "company": "US Cellular"
    },
    "address": {
      "line1": "10 Cellular way",
      "city": "New York",
      "region": "NY",
      "postalCode": "10001"
    },
    "phone": {
      "type": "CELL",
      "country": "+1",
      "number": "2013329944"
    },
    "payeeId": "payee-1001",
    "merchantAccountIds": [
      "999900008888"
    ],
    "status": "ACTIVE",
    "expiresTimestamp": "2025-03-15T13:29:19+0000"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Payee with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Update Payee

Used to update an existing payee. The payee type must match the existing payee. This call updates the payee's fields to the values provided. If a field is not provided, the payee's field is not updated

```csharp
UpdatePayeeAsync(
    Guid xFapiInteractionId,
    string payeeId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PayeeForUpdateEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `payeeId` | `string` | Template, Required | Payee Identifier. Uniquely identifies a payee<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PayeeForUpdateEntity`](../../doc/models/payee-for-update-entity.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayeeEntity](../../doc/models/payee-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string payeeId = "payeeId8";
string idempotencyKey = "idempotency-key4";
PayeeForUpdateEntity body = new PayeeForUpdateEntity
{
    Merchant = new MerchantForUpdateEntity1
    {
        DisplayName = "My Business Cell Phone Biller",
    },
};

try
{
    ApiResponse<PayeeEntity> result = await payeeManagementController.UpdatePayeeAsync(
        xFapiInteractionId,
        payeeId,
        idempotencyKey,
        null,
        body
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "merchant": {
    "displayName": "My Cell Phone Biller",
    "name": {
      "company": "US Cellular"
    },
    "address": {
      "line1": "10 Cellular way",
      "city": "New York",
      "region": "NY",
      "postalCode": "10001"
    },
    "phone": {
      "type": "CELL",
      "country": "+1",
      "number": "2013329944"
    },
    "payeeId": "payee-1001",
    "merchantAccountIds": [
      "999900008888"
    ],
    "status": "ACTIVE",
    "expiresTimestamp": "2025-03-15T13:29:19+0000"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Payee with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Duplicate Request | [`PayeeEntityErrorException`](../../doc/models/payee-entity-error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Delete Payee

Delete a payee

```csharp
DeletePayeeAsync(
    Guid xFapiInteractionId,
    string payeeId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `payeeId` | `string` | Template, Required | Payee Identifier. Uniquely identifies a payee<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PayeeEntity](../../doc/models/payee-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string payeeId = "payeeId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PayeeEntity> result = await payeeManagementController.DeletePayeeAsync(
        xFapiInteractionId,
        payeeId,
        fdxApiActorType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "merchant": {
    "status": "DELETED"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Payee cannot be modified or deleted | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Payee with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

