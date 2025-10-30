
# Recipient Provider

Record of Recipient at the Provider. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type object.*

## Structure

`RecipientProvider`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientName` | `string` | Required | The Data Recipient or Data Recipient Application name displayed by Data Provider during the consent Flow as well as in the Consent Dashboard<br><br>**Constraints**: *Maximum Length*: `256` |
| `Description` | `string` | Optional | A short description of the Data Recipient application |
| `RedirectUris` | `List<string>` | Required | An array of eligible Redirect URI targets |
| `LogoUri` | `string` | Optional | Data Recipient Logo URL location |
| `ClientUri` | `string` | Optional | The URI which provides additional information about the Data Recipient |
| `Contacts` | `List<string>` | Optional | Array of strings representing ways to contact individuals responsible for the Data Recipient application |
| `Scope` | `string` | Optional | String form field with a list of data clusters |
| `DurationType` | [`List<ConsentDurationType>`](../../doc/models/consent-duration-type.md) | Optional | The duration of consent for the Data Recipient consumers |
| `DurationPeriod` | `int?` | Optional | The maximum consent duration in days for duration_type TIME_BOUND for the Data Recipient, effective from the date of consent |
| `LookbackPeriod` | `int?` | Optional | The maximum number of days allowed for Data Recipient to obtain in transaction history, effective from the current date |
| `RegistryReferences` | [`List<RegistryReference>`](../../doc/models/registry-reference.md) | Optional | An array of external registries containing registered entity name, registered entity id and registry fields for the registries where the data recipient is registered |
| `Intermediaries` | [`List<Intermediary>`](../../doc/models/intermediary.md) | Optional | An array of the intermediaries for this data recipient |
| `ClientId` | `string` | Required | OAuth 2.0 client identifier.  Unique ID representing Data Recipient and Identity Chain combination |
| `ClientSecret` | `string` | Optional | OAuth 2.0 client secret string |
| `GrantTypes` | `List<string>` | Required | Array of OAuth 2.0 grants made available to the Data Recipient |
| `TokenEndpointAuthMethod` | `string` | Required | Requested Authentication method for Authorization Server |
| `RegistrationClientUri` | `string` | Optional | Fully qualified URI for subsequent DCR calls (GET, PUT, DELETE) for managing the Data Recipient registration |
| `Status` | `string` | Required | Status of FDX OAuth 2.0 extension |
| `RegistrationAccessToken` | `string` | Optional | String containing a unique DCR access token to be used in subsequent operations to manage the Data Recipient |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "client_name": "client_name0",
  "description": "description6",
  "redirect_uris": [
    "redirect_uris9",
    "redirect_uris0"
  ],
  "logo_uri": "logo_uri2",
  "client_uri": "client_uri4",
  "contacts": [
    "contacts3",
    "contacts4"
  ],
  "scope": "scope6",
  "client_id": "client_id8",
  "grant_types": [
    "grant_types7",
    "grant_types8",
    "grant_types9"
  ],
  "token_endpoint_auth_method": "token_endpoint_auth_method8",
  "status": "status8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

