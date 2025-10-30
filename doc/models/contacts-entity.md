
# Contacts Entity

Employer's various contact information

*This model accepts additional fields of type object.*

## Structure

`ContactsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emails` | `List<string>` | Optional | Array of the contact email addresses |
| `Addresses` | [`List<DeliveryAddress>`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `Telephones` | [`List<TelephoneNumber>`](../../doc/models/telephone-number.md) | Optional | Array of the contact telephone numbers |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "emails": [
    "emails3"
  ],
  "addresses": [
    {
      "line1": "line16",
      "line2": "line28",
      "line3": "line36",
      "city": "city4",
      "region": "region0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "telephones": [
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "FAX",
      "country": "country0",
      "number": "number4",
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

