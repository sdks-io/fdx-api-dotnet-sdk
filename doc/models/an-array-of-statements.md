
# An Array of Statements

A paginated array of account statements

*This model accepts additional fields of type object.*

## Structure

`AnArrayOfStatements`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Offset IDs for navigating result sets |
| `Links` | [`PageMetadataLinks`](../../doc/models/page-metadata-links.md) | Optional | Resource URLs for navigating result sets |
| `Statements` | [`List<StatementEntity>`](../../doc/models/statement-entity.md) | Optional | An array of Statement, each with its HATEOAS link to retrieve the account statement |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "page": {
    "nextOffset": "nextOffset4",
    "prevOffset": "prevOffset0",
    "totalElements": 88,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "links": {
    "next": {
      "href": "href4",
      "action": "DELETE",
      "rel": "rel8",
      "types": [
        "image/png"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "prev": {
      "href": "href8",
      "action": "GET",
      "rel": "rel2",
      "types": [
        "image/tiff"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "statements": [
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13",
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
    },
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

