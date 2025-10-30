
# Party Entity

FDX Participant - an entity or person that is a part of a FDX API transaction

*This model accepts additional fields of type object.*

## Structure

`PartyEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Human recognizable common name |
| `Type` | [`PartyType`](../../doc/models/party-type.md) | Required | Extensible string enum identifying the type of the party |
| `HomeUri` | `string` | Optional | URI for party, where an end user could learn more about the company or application involved in the data sharing chain |
| `LogoUri` | `string` | Optional | URI for a logo asset to be displayed to the end user |
| `Registry` | [`Registry?`](../../doc/models/registry.md) | Optional | The registry containing the party's registration with name and id: FDX, GLEIF, ICANN, PRIVATE |
| `RegisteredEntityName` | `string` | Optional | Registered name of party |
| `RegisteredEntityId` | `string` | Optional | Registered id of party |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "type": "DATA_RECIPIENT",
  "homeUri": "homeUri6",
  "logoUri": "logoUri8",
  "registry": "FDX",
  "registeredEntityName": "registeredEntityName8",
  "registeredEntityId": "registeredEntityId0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

