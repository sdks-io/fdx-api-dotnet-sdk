
# Direct Deposit Entity

Direct deposit details

*This model accepts additional fields of type object.*

## Structure

`DirectDepositEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DirectDepositId` | `string` | Optional | Unique identifier of the direct deposit configuration<br><br>**Constraints**: *Maximum Length*: `256` |
| `RegistrationTypeCode` | `string` | Optional | Type code of a registration for a direct deposit account |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "directDepositId": "directDepositId2",
  "registrationTypeCode": "registrationTypeCode0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

