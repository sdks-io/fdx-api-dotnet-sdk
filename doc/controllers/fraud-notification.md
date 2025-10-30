# Fraud Notification

```csharp
FraudNotificationController fraudNotificationController = client.FraudNotificationController;
```

## Class Name

`FraudNotificationController`


# Report Suspected Fraud Incident

Notify Data Provider of suspected fraud

```csharp
ReportSuspectedFraudIncidentAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.SuspectedFraudIncidentEntity body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`SuspectedFraudIncidentEntity`](../../doc/models/suspected-fraud-incident-entity.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
SuspectedFraudIncidentEntity body = new SuspectedFraudIncidentEntity
{
    Type = "RISK",
    SuspectedIncidentId = "0a318518-ca16-4e66-be76-865a632ea771",
    Reporter = new PartyEntity
    {
        Name = "ABC Inc",
        Type = PartyType.DataAccessPlatform,
        HomeUri = "http://example.com",
        LogoUri = "http://example.com",
        Registry = Registry.Fdx,
        RegisteredEntityName = "ABC",
        RegisteredEntityId = "ABC123",
    },
};

try
{
    await fraudNotificationController.ReportSuspectedFraudIncidentAsync(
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

