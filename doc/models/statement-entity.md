
# Statement Entity

An account statement

*This model accepts additional fields of type object.*

## Structure

`StatementEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Optional | Corresponds to accountId in Account entity<br><br>**Constraints**: *Maximum Length*: `256` |
| `StatementId` | `string` | Optional | Long-term persistent identity of the statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `StatementDate` | `DateTime?` | Optional | Date of the statement |
| `Description` | `string` | Optional | Description of statement |
| `Links` | [`List<HateoasLink>`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs |
| `Status` | [`DocumentStatus2?`](../../doc/models/document-status-2.md) | Optional | Availability status of statement |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "statementDate": "2021-07-15",
  "accountId": "accountId8",
  "statementId": "statementId2",
  "description": "description8",
  "links": [
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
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

