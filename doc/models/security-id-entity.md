
# Security Id Entity

Unique identifier for a security

*This model accepts additional fields of type object.*

## Structure

`SecurityIdEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Security identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `IdType` | [`SecurityIdType1?`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "idType": "CMC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

