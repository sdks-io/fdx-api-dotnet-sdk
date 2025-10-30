# Recipients

Manage recipients

```csharp
RecipientsController recipientsController = client.RecipientsController;
```

## Class Name

`RecipientsController`

## Methods

* [Create Recipient](../../doc/controllers/recipients.md#create-recipient)
* [Get Recipient](../../doc/controllers/recipients.md#get-recipient)
* [Update Recipient](../../doc/controllers/recipients.md#update-recipient)
* [Delete Recipient](../../doc/controllers/recipients.md#delete-recipient)
* [Get Registry Recipients](../../doc/controllers/recipients.md#get-registry-recipients)
* [Get Registry Recipient](../../doc/controllers/recipients.md#get-registry-recipient)


# Create Recipient

Request to Register Recipient by Creating a Recipient Record

```csharp
CreateRecipientAsync(
    Guid xFapiInteractionId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.RecipientRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecipientRequest`](../../doc/models/recipient-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RecipientProvider](../../doc/models/recipient-provider.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
RecipientRequest body = new RecipientRequest
{
    ClientName = "My Example Client",
    RedirectUris = new List<string>
    {
        "https://partner.example/callback",
    },
    Description = "Recipient Application servicing financial use case requiring permissioned data sharing",
    LogoUri = "https://client.example.org/logo.png",
    ClientUri = "https://example.net/",
    Contacts = new List<string>
    {
        "support@example.net",
    },
    Scope = "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
    DurationType = new List<ConsentDurationType>
    {
        ConsentDurationType.TimeBound,
    },
    DurationPeriod = 365,
    LookbackPeriod = 365,
    RegistryReferences = new List<RegistryReference>
    {
        new RegistryReference
        {
            RegisteredEntityName = "Official recipient name",
            RegisteredEntityId = "4HCHXIURY78NNH6JH",
            Registry = Registry.Gleif,
        },
    },
    Intermediaries = new List<Intermediary>
    {
        new Intermediary
        {
            Name = "Data Access Platform Name",
            Description = "Data Access Platform specializing in servicing permissioned data sharing for Data Recipients",
            Uri = "https://partner.example/",
            LogoUri = "https://partner.example/logo.png",
            Contacts = new List<string>
            {
                "support@partner.com",
            },
            RegistryReferences = new List<RegistryReference>
            {
                new RegistryReference
                {
                    RegisteredEntityName = "Data Access Platform listed company Name",
                    RegisteredEntityId = "JJH7776512TGMEJSG",
                    Registry = Registry.Fdx,
                },
            },
        },
        new Intermediary
        {
            Name = "Digital Service Provider Name",
            Description = "Digital Service Provider to the Recipient",
            Uri = "https://sub-partner-one.example/",
            LogoUri = "https://sub-partner-one.example/logo.png",
            Contacts = new List<string>
            {
                "support@sub-partner-one.com",
            },
            RegistryReferences = new List<RegistryReference>
            {
                new RegistryReference
                {
                    RegisteredEntityName = "Service Provider listed company Name",
                    RegisteredEntityId = "9LUQNDG778LI9D1",
                    Registry = Registry.Gleif,
                },
            },
        },
    },
};

try
{
    ApiResponse<RecipientProvider> result = await recipientsController.CreateRecipientAsync(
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
  "client_id": "V8tvEkZWhDAdxSaKGUJZ",
  "client_secret": "SpsuwZIxnp8bBEhp5sk1EKiIKTZ4X4DKU",
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "token_endpoint_auth_method": "private_key_jwt",
  "registration_client_uri": "https://server.example.com/register/V8tvEkZWhDAdxSaKGUJZ",
  "status": "Approved",
  "registration_access_token": "V8tvEkZWhDAdxSaKGUJZ",
  "client_name": "My Example Client",
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ],
  "intermediaries": [
    {
      "name": "Data Access Platform Name",
      "description": "Data Access Platform specializing in servicing permissioned data sharing for Data Recipients",
      "uri": "https://partner.example/",
      "logo_uri": "https://partner.example/logo.png",
      "contacts": [
        "support@partner.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Data Access Platform listed company Name",
          "registered_entity_id": "JJH7776512TGMEJSG",
          "registry": "FDX"
        }
      ]
    },
    {
      "name": "Digital Service Provider Name",
      "description": "Digital Service Provider to the Recipient",
      "uri": "https://sub-partner-one.example/",
      "logo_uri": "https://sub-partner-one.example/logo.png",
      "contacts": [
        "support@sub-partner-one.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Service Provider listed company Name",
          "registered_entity_id": "9LUQNDG778LI9D1",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Recipient

Get a specific recipient data identified with clientId

```csharp
GetRecipientAsync(
    Guid xFapiInteractionId,
    string clientId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RecipientProvider](../../doc/models/recipient-provider.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string clientId = "clientId6";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<RecipientProvider> result = await recipientsController.GetRecipientAsync(
        xFapiInteractionId,
        clientId,
        fdxApiActorType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Update Recipient

Update data for a specific recipient identified with clientId

```csharp
UpdateRecipientAsync(
    Guid xFapiInteractionId,
    string clientId,
    Models.FdxApiActorType? fdxApiActorType = null,
    Models.RecipientRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecipientRequest`](../../doc/models/recipient-request.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RecipientProvider](../../doc/models/recipient-provider.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string clientId = "clientId6";
RecipientRequest body = new RecipientRequest
{
    ClientName = "My Example Client",
    RedirectUris = new List<string>
    {
        "https://partner.example/callback",
    },
    Description = "Recipient Application servicing financial use case requiring permissioned data sharing",
    LogoUri = "https://client.example.org/logo.png",
    ClientUri = "https://example.net/",
    Contacts = new List<string>
    {
        "support@example.net",
    },
    Scope = "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
    DurationType = new List<ConsentDurationType>
    {
        ConsentDurationType.TimeBound,
    },
    DurationPeriod = 365,
    LookbackPeriod = 365,
    RegistryReferences = new List<RegistryReference>
    {
        new RegistryReference
        {
            RegisteredEntityName = "Official recipient name",
            RegisteredEntityId = "4HCHXIURY78NNH6JH",
            Registry = Registry.Gleif,
        },
    },
    Intermediaries = new List<Intermediary>
    {
        new Intermediary
        {
            Name = "Data Access Platform Name",
            Description = "Data Access Platform specializing in servicing permissioned data sharing for Data Recipients",
            Uri = "https://partner.example/",
            LogoUri = "https://partner.example/logo.png",
            Contacts = new List<string>
            {
                "support@partner.com",
            },
            RegistryReferences = new List<RegistryReference>
            {
                new RegistryReference
                {
                    RegisteredEntityName = "Data Access Platform listed company Name",
                    RegisteredEntityId = "JJH7776512TGMEJSG",
                    Registry = Registry.Fdx,
                },
            },
        },
        new Intermediary
        {
            Name = "Digital Service Provider Name",
            Description = "Digital Service Provider to the Recipient",
            Uri = "https://sub-partner-one.example/",
            LogoUri = "https://sub-partner-one.example/logo.png",
            Contacts = new List<string>
            {
                "support@sub-partner-one.com",
            },
            RegistryReferences = new List<RegistryReference>
            {
                new RegistryReference
                {
                    RegisteredEntityName = "Service Provider listed company Name",
                    RegisteredEntityId = "9LUQNDG778LI9D1",
                    Registry = Registry.Gleif,
                },
            },
        },
    },
};

try
{
    ApiResponse<RecipientProvider> result = await recipientsController.UpdateRecipientAsync(
        xFapiInteractionId,
        clientId,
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


# Delete Recipient

Delete data for a specific recipient identified with clientId

```csharp
DeleteRecipientAsync(
    Guid xFapiInteractionId,
    string clientId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `clientId` | `string` | Template, Required | Client Identifier. Uniquely identifies a Client<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

`Task`

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string clientId = "clientId6";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    await recipientsController.DeleteRecipientAsync(
        xFapiInteractionId,
        clientId,
        fdxApiActorType
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Registry Recipients

Get recipients

```csharp
GetRegistryRecipientsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RecipientRecordsAtEcosystemRegistry](../../doc/models/recipient-records-at-ecosystem-registry.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<RecipientRecordsAtEcosystemRegistry> result = await recipientsController.GetRegistryRecipientsAsync(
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
    "nextOffset": "nextoffset",
    "prevOffset": "prevoffset",
    "total": 5000
  },
  "links": {
    "next": {
      "href": "/recipients?offset=nextoffset"
    },
    "prev": {
      "href": "/recipients?offset=prevoffset"
    }
  },
  "recipients": [
    {
      "recipient_id": "12345",
      "client_name": "My Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example1.org/logo.png",
      "client_uri": "https://example1.net/",
      "contacts": [
        "support@example1.net"
      ],
      "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "4HCHXIURY78NNH6JH",
          "registry": "GLEIF"
        }
      ]
    },
    {
      "recipient_id": "23456",
      "client_name": "Another Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example2.org/logo.png",
      "client_uri": "https://example2.net/",
      "contacts": [
        "support@example2.net"
      ],
      "scope": "ACCOUNT_DETAILED INVESTMENTS",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "8XKSJGEU2465KSOGI",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Registry Recipient

Get a specific recipient

```csharp
GetRegistryRecipientAsync(
    Guid xFapiInteractionId,
    string recipientId,
    Models.FdxApiActorType? fdxApiActorType = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `Guid` | Header, Required | Unique identifier for this interaction |
| `recipientId` | `string` | Template, Required | Recipient Identifier. Uniquely identifies a Recipient<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType?`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RecipientRecordAtEcosystemRegistry](../../doc/models/recipient-record-at-ecosystem-registry.md).

## Example Usage

```csharp
Guid xFapiInteractionId = new Guid("c770aef3-6784-41f7-8e0e-ff5f97bddb3a");
string recipientId = "recipientId4";
FdxApiActorType? fdxApiActorType = FdxApiActorType.Batch;
try
{
    ApiResponse<RecipientRecordAtEcosystemRegistry> result = await recipientsController.GetRegistryRecipientAsync(
        xFapiInteractionId,
        recipientId,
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
  "recipient_id": "12345",
  "client_name": "My Example Client",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "ACCOUNT_DETAILED TRANSACTIONS INVESTMENTS",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ]
}
```

