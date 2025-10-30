# Internal Transfers

```csharp
InternalTransfersController internalTransfersController = client.InternalTransfersController;
```

## Class Name

`InternalTransfersController`

## Methods

* [Search for Transfers](../../doc/controllers/internal-transfers.md#search-for-transfers)
* [Request Account Transfer](../../doc/controllers/internal-transfers.md#request-account-transfer)
* [Get Transfer](../../doc/controllers/internal-transfers.md#get-transfer)
* [Cancel Transfer](../../doc/controllers/internal-transfers.md#cancel-transfer)


# Search for Transfers

Search for transfers

```csharp
SearchForTransfersAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    string updatedSince = null,
    string offset = null,
    int? limit = null,
    DateTime? searchStartTransferDate = null,
    DateTime? searchEndTransferDate = null,
    List<string> searchFromAccountIds = null,
    List<string> searchToAccountIds = null,
    List<Models.PaymentStatus> searchStatuses = null,
    List<string> searchTransferIds = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `updatedSince` | `string` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `searchStartTransferDate` | `DateTime?` | Query, Optional | Start time for use in retrieval of transfers by transfer date |
| `searchEndTransferDate` | `DateTime?` | Query, Optional | End time for use in retrieval of transfers by transfer date |
| `searchFromAccountIds` | `List<string>` | Query, Optional | Search for transfers by source account |
| `searchToAccountIds` | `List<string>` | Query, Optional | Search for transfers by source account |
| `searchStatuses` | [`List<PaymentStatus>`](../../doc/models/payment-status.md) | Query, Optional | Search for transfers by source account |
| `searchTransferIds` | `List<string>` | Query, Optional | Search for transfers by id |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransfersEntity](../../doc/models/transfers-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
DateTime? searchStartTransferDate = DateTime.Parse("2021-07-15");
DateTime? searchEndTransferDate = DateTime.Parse("2021-07-15");
try
{
    ApiResponse<TransfersEntity> result = await internalTransfersController.SearchForTransfersAsync(
        xFapiInteractionId,
        fdxApiActorType,
        null,
        null,
        null,
        searchStartTransferDate,
        searchEndTransferDate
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
| 400 | Start or end date value is not in the ISO 8601 format | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Data not found for request parameters | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Request Account Transfer

Create a transfer between accounts

```csharp
RequestAccountTransferAsync(
    Guid xFapiInteractionId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.TransferForCreateEntity1 body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TransferForCreateEntity1`](../../doc/models/transfer-for-create-entity-1.md) | Body, Optional | Data of the transfer request |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransferEntity](../../doc/models/transfer-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string idempotencyKey = "idempotency-key4";
TransferForCreateEntity1 body = new TransferForCreateEntity1
{
    TransferId = "MY-TRANSFER-ID",
    FromAccountId = "ACCOUNT-123",
    ToAccountId = "ACCOUNT-456",
    Amount = 100,
    Memo = "FDX Transfer Example",
    PaymentDetails = new PaymentDetailsEntity
    {
        PrincipalAmount = 75,
        InterestAmount = 10,
        InsuranceAmount = 5,
        EscrowAmount = 5,
        PmiAmount = 5,
        FeesAmount = 0,
    },
};

try
{
    ApiResponse<TransferEntity> result = await internalTransfersController.RequestAccountTransferAsync(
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Source account does not have sufficient funds | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Account not authorized for transfer | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Requested transfer is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Duplicate transfer request | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Transfer

Get a transfer been accounts

```csharp
GetTransferAsync(
    Guid xFapiInteractionId,
    string transferId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `transferId` | `string` | Template, Required | Transfer identifier |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransferEntity](../../doc/models/transfer-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string transferId = "transferId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<TransferEntity> result = await internalTransfersController.GetTransferAsync(
        xFapiInteractionId,
        transferId,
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```


# Cancel Transfer

Cancel a transfer between accounts

```csharp
CancelTransferAsync(
    Guid xFapiInteractionId,
    string transferId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `transferId` | `string` | Template, Required | Transfer identifier |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransferEntity](../../doc/models/transfer-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string transferId = "transferId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<TransferEntity> result = await internalTransfersController.CancelTransferAsync(
        xFapiInteractionId,
        transferId,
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
  "transferId": "MY-TRANSFER-ID",
  "fromAccountId": "ACCOUNT-123",
  "toAccountId": "ACCOUNT-456",
  "amount": 100,
  "memo": "FDX Transfer Example",
  "paymentDetails": {
    "principalAmount": 75,
    "interestAmount": 10,
    "insuranceAmount": 5,
    "escrowAmount": 5,
    "pmiAmount": 5,
    "feesAmount": 0
  },
  "referenceId": "FI-TRANSFER-ID",
  "status": "SCHEDULED",
  "transferTime": "2021-03-14T13:15:30.751Z"
}
```

