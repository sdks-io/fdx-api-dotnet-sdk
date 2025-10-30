
# Recurring Payments Entity

A list of recurring payments

*This model accepts additional fields of type object.*

## Structure

`RecurringPaymentsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Offset IDs for navigating result sets |
| `Updates` | [`UpdatesMetadataEntity2`](../../doc/models/updates-metadata-entity-2.md) | Optional | Update IDs for retrieving updates since query |
| `Links` | [`SynchronizableArrayLinksEntity2`](../../doc/models/synchronizable-array-links-entity-2.md) | Optional | Resource URLs for navigating result sets |
| `RecurringPayments` | [`List<RecurringPaymentEntity>`](../../doc/models/recurring-payment-entity.md) | Required | Recurring payments retrieved by the operation |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "recurringPayments": [
    {
      "frequency": "QUARTERLY",
      "fromAccountId": "fromAccountId4",
      "toPayeeId": "toPayeeId8",
      "amount": 24.72,
      "dueDate": "2021-07-15",
      "scheduledTimestamp": "07/15/2021 14:46:41",
      "cancelledTimestamp": "07/15/2021 14:46:41",
      "processedTimestamp": "07/15/2021 14:46:41",
      "failedTimestamp": "07/15/2021 14:46:41",
      "status": "PROCESSED",
      "duration": {
        "type": "NOEND",
        "numberOfTimes": 181.2,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "merchantAccountId": "merchantAccountId8",
      "recurringPaymentId": "recurringPaymentId2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "page": {
    "nextOffset": "nextOffset4",
    "prevOffset": "prevOffset0",
    "totalElements": 88,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updates": {
    "nextUpdateId": "nextUpdateId4",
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
    "updates": {
      "href": "href2",
      "action": "PATCH",
      "rel": "rel6",
      "types": [
        "image/jpeg"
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

