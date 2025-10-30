
# Consent Revocation Entity

Details of request to revoke consent grant

*This model accepts additional fields of type object.*

## Structure

`ConsentRevocationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | [`ConsentGrantStatus1?`](../../doc/models/consent-grant-status-1.md) | Optional | The status of the consent = REVOKED |
| `Reason` | [`ConsentUpdateReason1?`](../../doc/models/consent-update-reason-1.md) | Optional | The reason for consent revocation |
| `Initiator` | [`PartyType1?`](../../doc/models/party-type-1.md) | Optional | The party initiating consent revocation |
| `UpdatedTime` | `DateTime?` | Optional | When the consent grant was revoked |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "updatedTime": "07/15/2021 14:46:41",
  "status": "EXPIRED",
  "reason": "BUSINESS_RULE",
  "initiator": "MERCHANT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

