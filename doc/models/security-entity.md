
# Security Entity

A base Security entity which defines the type of this security

*This model accepts additional fields of type object.*

## Structure

`SecurityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SecurityCategory` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "securityCategory": "Sweep Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "currentBalance": 211.94,
  "availableBalance": 78.44,
  "balanceAsOf": "2016-03-13T12:52:32.123Z",
  "checks": false
}
```

