# Event Notifications

```csharp
EventNotificationsController eventNotificationsController = client.EventNotificationsController;
```

## Class Name

`EventNotificationsController`

## Methods

* [Create Notification Subscription](../../doc/controllers/event-notifications.md#create-notification-subscription)
* [Get Notification Subscription](../../doc/controllers/event-notifications.md#get-notification-subscription)
* [Delete Notification Subscription](../../doc/controllers/event-notifications.md#delete-notification-subscription)
* [Publish Notification](../../doc/controllers/event-notifications.md#publish-notification)
* [Get Notifications](../../doc/controllers/event-notifications.md#get-notifications)


# Create Notification Subscription

Creates notification subscription entry on the server

```csharp
CreateNotificationSubscriptionAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.NotificationSubscriptionEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md) | Body, Optional | Notification subscription |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationSubscriptionEntity](../../doc/models/notification-subscription-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
NotificationSubscriptionEntity body = new NotificationSubscriptionEntity
{
    Type = NotificationType.ConsentRevoked,
    Category = NotificationCategory1.Consent,
    CallbackUrl = "https://abc.com/notification",
    Subscriber = new PartyEntity
    {
        Name = "ABC Inc",
        Type = PartyType.DataAccessPlatform,
        HomeUri = "https://abc.com/logo",
        LogoUri = "https://abc.com/logo",
        Registry = Registry.Fdx,
        RegisteredEntityName = "ABC",
        RegisteredEntityId = "ABC123",
    },
    EffectiveDate = DateTime.Parse("2021-11-24"),
    SubscriptionId = "GUID-SubscriptionId1",
};

try
{
    ApiResponse<NotificationSubscriptionEntity> result = await eventNotificationsController.CreateNotificationSubscriptionAsync(
        xFapiInteractionId,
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
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Notification Subscription

Call to get notification subscription

```csharp
GetNotificationSubscriptionAsync(
    Guid xFapiInteractionId,
    string subscriptionId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `subscriptionId` | `string` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationSubscriptionEntity](../../doc/models/notification-subscription-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string subscriptionId = "subscriptionId0";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<NotificationSubscriptionEntity> result = await eventNotificationsController.GetNotificationSubscriptionAsync(
        xFapiInteractionId,
        subscriptionId,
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
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Delete Notification Subscription

Delete a notification subscription

```csharp
DeleteNotificationSubscriptionAsync(
    Guid xFapiInteractionId,
    string subscriptionId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `subscriptionId` | `string` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string subscriptionId = "subscriptionId0";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    await eventNotificationsController.DeleteNotificationSubscriptionAsync(
        xFapiInteractionId,
        subscriptionId,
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
| 400 | Bad Request | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Publish Notification

Publish Notification

```csharp
PublishNotificationAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.NotificationEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`NotificationEntity`](../../doc/models/notification-entity.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
NotificationEntity body = new NotificationEntity
{
    NotificationId = "req123456-GUID",
    Type = NotificationType.ConsentRevoked,
    SentOn = DateTime.ParseExact("2021-07-15T14:46:41.375Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Category = NotificationCategory1.Security,
    Publisher = new PartyEntity
    {
        Name = "XYZ Inc",
        Type = PartyType.DataAccessPlatform,
        HomeUri = "http://example.com",
        LogoUri = "http://example.com",
        Registry = Registry.Fdx,
        RegisteredEntityName = "XYZ",
        RegisteredEntityId = "xyz1234",
    },
    NotificationPayload = new NotificationPayloadEntity2
    {
        Id = "ConsentID-1",
        IdType = NotificationPayloadIdType2.Consent,
        CustomFields = new FiAttributeEntity
        {
            Name = "INITIATOR",
            MValue = "INDIVIDUAL",
        },
    },
    Severity = NotificationSeverity2.Emergency,
    Priority = NotificationPriority2.High,
    Subscriber = new PartyEntity
    {
        Name = "ABC Inc",
        Type = PartyType.DataAccessPlatform,
        HomeUri = "http://example.com",
        LogoUri = "http://example.com",
        Registry = Registry.Fdx,
        RegisteredEntityName = "ABC",
        RegisteredEntityId = "ABC123",
    },
    Url = new HateoasLink
    {
        Href = "https://api.xyz.com/fdx/v6/consents/ConsentID-1/revocation",
        Action = HttpActionType.Get,
        Rel = "consent",
        Types = new List<ContentTypes>
        {
            ContentTypes.EnumApplicationjson,
        },
    },
};

try
{
    await eventNotificationsController.PublishNotificationAsync(
        xFapiInteractionId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Notifications

Get Notifications

```csharp
GetNotificationsAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    int? limit = null,
    string offset = null,
    string dataRecipientId = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `limit` | `int?` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `offset` | `string` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `dataRecipientId` | `string` | Query, Optional | ID of Data Recipient (DR), omit for all DRs of a Data Access Platform<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationsEntity](../../doc/models/notifications-entity.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<NotificationsEntity> result = await eventNotificationsController.GetNotificationsAsync(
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
  "notifications": [
    {
      "notificationId": "0a318518-ca16-4e66-1234",
      "type": "RISK",
      "sentOn": "2021-07-15T14:46:41.375Z",
      "category": "FRAUD",
      "severity": "EMERGENCY",
      "priority": "HIGH",
      "publisher": {
        "name": "XYZ Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "XYZ",
        "registeredEntityId": "xyz1234"
      },
      "subscriber": {
        "name": "ABC Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "ABC",
        "registeredEntityId": "ABC123"
      },
      "notificationPayload": {
        "id": "0a318518-ca16-4e66-be76-865a632ea771",
        "idType": "ACCOUNT"
      },
      "url": {
        "href": "https://api.xyz.com/fdx/v4/notifications?dataRecipientId=FIREFLY",
        "action": "GET",
        "rel": "notification",
        "types": [
          "application/json"
        ]
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

