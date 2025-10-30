# Payment Initiation Parties

```csharp
PaymentInitiationPartiesController paymentInitiationPartiesController = client.PaymentInitiationPartiesController;
```

## Class Name

`PaymentInitiationPartiesController`

## Methods

* [Create Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#create-payment-initiation-party)
* [List Payment Initiation Parties](../../doc/controllers/payment-initiation-parties.md#list-payment-initiation-parties)
* [Get Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#get-payment-initiation-party)
* [Update Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#update-payment-initiation-party)
* [Delete Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#delete-payment-initiation-party)
* [Create Payment Method](../../doc/controllers/payment-initiation-parties.md#create-payment-method)
* [Get Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#get-payment-method-registration)
* [Delete Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#delete-payment-method-registration)
* [Update Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#update-payment-method-registration)


# Create Payment Initiation Party

Create a payment initiation party associated with a customer profile

```csharp
CreatePaymentInitiationPartyAsync(
    Guid xFapiInteractionId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PaymentInitiationPartyEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyEntity`](../../doc/models/payment-initiation-party-entity.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInitiationPartyCreateResponseEntity](../../doc/models/payment-initiation-party-create-response-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string idempotencyKey = "idempotency-key4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
PaymentInitiationPartyEntity body = new PaymentInitiationPartyEntity
{
    Name = "name6",
    Type = PartyType.Merchant,
    ExpiresTimestamp = DateTime.ParseExact("07/15/2021 14:46:41", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};

try
{
    ApiResponse<PaymentInitiationPartyCreateResponseEntity> result = await paymentInitiationPartiesController.CreatePaymentInitiationPartyAsync(
        xFapiInteractionId,
        idempotencyKey,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# List Payment Initiation Parties

Retrieve the payment initiation parties associated with a customer profile

```csharp
ListPaymentInitiationPartiesAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    string offset = null,
    int? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInitiationPartiesEntity](../../doc/models/payment-initiation-parties-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PaymentInitiationPartiesEntity> result = await paymentInitiationPartiesController.ListPaymentInitiationPartiesAsync(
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Payment Initiation Party

Retrieve the payment initiation party details by ID

```csharp
GetPaymentInitiationPartyAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInitiationPartyEntity](../../doc/models/payment-initiation-party-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PaymentInitiationPartyEntity> result = await paymentInitiationPartiesController.GetPaymentInitiationPartyAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Update Payment Initiation Party

Update the payment initiation party associated with a customer profile

```csharp
UpdatePaymentInitiationPartyAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PaymentInitiationPartyEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyEntity`](../../doc/models/payment-initiation-party-entity.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
string idempotencyKey = "idempotency-key4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
PaymentInitiationPartyEntity body = new PaymentInitiationPartyEntity
{
    Name = "name6",
    Type = PartyType.Merchant,
    ExpiresTimestamp = DateTime.ParseExact("07/15/2021 14:46:41", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};

try
{
    await paymentInitiationPartiesController.UpdatePaymentInitiationPartyAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
        idempotencyKey,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Delete Payment Initiation Party

Remove the payment initiation party associated with a customer profile

```csharp
DeletePaymentInitiationPartyAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    await paymentInitiationPartiesController.DeletePaymentInitiationPartyAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Create Payment Method

Registration of a payment initiation party to a payment method

```csharp
CreatePaymentMethodAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    string idempotencyKey,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PaymentInitiationPartyToPaymentMethodEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyToPaymentMethodEntity`](../../doc/models/payment-initiation-party-to-payment-method-entity.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInitiationPartyMethodCreateResponseEntity](../../doc/models/payment-initiation-party-method-create-response-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
string idempotencyKey = "idempotency-key4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PaymentInitiationPartyMethodCreateResponseEntity> result = await paymentInitiationPartiesController.CreatePaymentMethodAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
        idempotencyKey,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Payment Method Registration

Retrieve the details of a payment method registered with a payment initiation party

```csharp
GetPaymentMethodRegistrationAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    string paymentMethodRegistrationId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PaymentInitiationPartyToPaymentMethodEntity](../../doc/models/payment-initiation-party-to-payment-method-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
string paymentMethodRegistrationId = "paymentMethodRegistrationId4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<PaymentInitiationPartyToPaymentMethodEntity> result = await paymentInitiationPartiesController.GetPaymentMethodRegistrationAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
        paymentMethodRegistrationId,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Delete Payment Method Registration

Remove the registered payment method from a payment initiation party

```csharp
DeletePaymentMethodRegistrationAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    string paymentMethodRegistrationId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
string paymentMethodRegistrationId = "paymentMethodRegistrationId4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    await paymentInitiationPartiesController.DeletePaymentMethodRegistrationAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
        paymentMethodRegistrationId,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Update Payment Method Registration

Update the payment method registration associated with payment initiation party

```csharp
UpdatePaymentMethodRegistrationAsync(
    Guid xFapiInteractionId,
    string paymentInitiationPartyId,
    string paymentMethodRegistrationId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.PaymentInitiationPartyToPaymentMethodEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyToPaymentMethodEntity`](../../doc/models/payment-initiation-party-to-payment-method-entity.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string paymentInitiationPartyId = "paymentInitiationPartyId8";
string paymentMethodRegistrationId = "paymentMethodRegistrationId4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    await paymentInitiationPartiesController.UpdatePaymentMethodRegistrationAsync(
        xFapiInteractionId,
        paymentInitiationPartyId,
        paymentMethodRegistrationId,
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
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

