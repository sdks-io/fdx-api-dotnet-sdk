
# Intermediary

Data Access Platform, Service Provider, or any other entity in the data sharing chain between a Data Provider to a Data Recipient. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type object.*

## Structure

`Intermediary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of intermediary party |
| `Description` | `string` | Optional | A short description of the intermediary |
| `Uri` | `string` | Optional | A URL string of a web page providing information about the intermediary |
| `LogoUri` | `string` | Optional | A URL string that references a logo for this intermediary |
| `Contacts` | `List<string>` | Optional | Array of strings representing ways to contact people responsible for this intermediary |
| `RegistryReferences` | [`List<RegistryReference>`](../../doc/models/registry-reference.md) | Optional | Registry references for this intermediary |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "description": "description4",
  "uri": "uri8",
  "logo_uri": "logo_uri0",
  "contacts": [
    "contacts1",
    "contacts2",
    "contacts3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

