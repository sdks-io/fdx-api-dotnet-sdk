# Account Transactions

```csharp
AccountTransactionsController accountTransactionsController = client.AccountTransactionsController;
```

## Class Name

`AccountTransactionsController`

## Methods

* [Get Account Transaction Images](../../doc/controllers/account-transactions.md#get-account-transaction-images)
* [Search for Account Transactions](../../doc/controllers/account-transactions.md#search-for-account-transactions)


# Get Account Transaction Images

Get account transaction image

```csharp
GetAccountTransactionImagesAsync(
    Guid xFapiInteractionId,
    string accountId,
    string imageId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `imageId` | `string` | Template, Required | Image Identifier |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type dynamic.

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string accountId = "accountId0";
string imageId = "imageId4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<dynamic> result = await accountTransactionsController.GetAccountTransactionImagesAsync(
        xFapiInteractionId,
        accountId,
        imageId,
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
| 404 | Account or image with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 406 | Content Type not Supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Search for Account Transactions

Search for account transactions. Example: /accounts/{accountId}/transactions?startTime=value1&endTime=value2

```csharp
SearchForAccountTransactionsAsync(
    Guid xFapiInteractionId,
    string accountId,
    Models.FdxApiActorType? fdxApiActorType = null,
    DateTime? startTime = null,
    DateTime? endTime = null,
    string offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `accountId` | `string` | Template, Required | Account Identifier |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `startTime` | `DateTime?` | Query, Optional | Start time for use in retrieval of elements (ISO 8601) |
| `endTime` | `DateTime?` | Query, Optional | End time for use in retrieval of elements (ISO 8601) |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionsEntity](../../doc/models/transactions-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string accountId = "accountId0";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
DateTime? startTime = DateTime.Parse("2021-07-15");
DateTime? endTime = DateTime.Parse("2021-07-15");
try
{
    ApiResponse<TransactionsEntity> result = await accountTransactionsController.SearchForAccountTransactionsAsync(
        xFapiInteractionId,
        accountId,
        fdxApiActorType,
        startTime,
        endTime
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
    "nextOffset": "2",
    "total": 3
  },
  "links": {
    "next": {
      "href": "/accounts/33333/transactions?offSet=2&limit=10"
    }
  },
  "transactions": [
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "transactionId": "20002",
      "postedTimestamp": "2017-11-05T13:15:30.751Z",
      "description": "Direct deposit from XYZ Corp",
      "debitCreditMemo": "CREDIT",
      "amount": 1200.42,
      "payee": "XYZ Corp"
    },
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "transactionId": "20002",
      "postedTimestamp": "2017-11-05T13:15:31.751Z",
      "description": "Withdrawal from ATM",
      "debitCreditMemo": "DEBIT",
      "amount": 1200.42,
      "payee": "Account Owner"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Start or end date value is not in the ISO 8601 format | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

