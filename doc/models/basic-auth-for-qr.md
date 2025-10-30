
# Basic Auth for Qr

Tax form credentials container for QR Code purposes

*This model accepts additional fields of type object.*

## Structure

`BasicAuthForQr`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BasicAuth` | [`BasicAuthCredentials1`](../../doc/models/basic-auth-credentials-1.md) | Optional | The Basic Authentication credentials to retrieve a tax form |
| `Version` | [`FdxVersion?`](../../doc/models/fdx-version.md) | Optional | [Financial Data Exchange (FDX)](https://financialdataexchange.org/) schema version number (e.g. "V5.0"). |
| `SoftwareId` | `string` | Optional | The FDX registration ID of company or software generating this tax data |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "basicAuth": {
    "taxYear": 2018,
    "taxFormType": "Tax1099Ltc",
    "id": "id0",
    "passcode": "passcode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "version": "V6.1.0",
  "softwareId": "softwareId0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

