
# Employee Entity

Represents an employee

*This model accepts additional fields of type object.*

## Structure

`EmployeeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emails` | `List<string>` | Optional | Array of the contact email addresses |
| `Addresses` | [`List<DeliveryAddress>`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `Telephones` | [`List<TelephoneNumber>`](../../doc/models/telephone-number.md) | Optional | Array of the contact telephone numbers |
| `DateOfBirth` | `DateTime?` | Optional | The person's date of birth |
| `TaxId` | `string` | Optional | Country specific Tax Id associated with this customer (SIN or NAS in Canada, SSN or TIN in US, etc.) |
| `TaxIdCountry` | [`Iso3166CountryCode?`](../../doc/models/iso-3166-country-code.md) | Optional | Country originating the Customer's taxId element |
| `GovernmentId` | `string` | Optional | A federal (such as passport) or state (such as driver's license) issued identifier |
| `EmployeeId` | `string` | Optional | Provider's long-term persistent id for the employee<br><br>**Constraints**: *Maximum Length*: `256` |
| `Name` | [`IndividualName`](../../doc/models/individual-name.md) | Required | Employee's full name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "name": {
    "first": "first6",
    "middle": "middle6",
    "last": "last0",
    "suffix": "suffix0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "emails": [
    "emails7",
    "emails8",
    "emails9"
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
    },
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
    },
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
    }
  ],
  "taxId": "taxId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

