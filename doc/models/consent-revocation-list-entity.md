
# Consent Revocation List Entity

List of consent grant revocation requests

*This model accepts additional fields of type object.*

## Structure

`ConsentRevocationListEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Revocations` | [`List<ConsentRevocationEntity>`](../../doc/models/consent-revocation-entity.md) | Optional | The list of revocation requests |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "revocations": [
    {
      "status": "REVOKED",
      "reason": "BUSINESS_RULE",
      "initiator": "DATA_RECIPIENT",
      "updatedTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "status": "REVOKED",
      "reason": "BUSINESS_RULE",
      "initiator": "DATA_RECIPIENT",
      "updatedTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "status": "REVOKED",
      "reason": "BUSINESS_RULE",
      "initiator": "DATA_RECIPIENT",
      "updatedTime": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

