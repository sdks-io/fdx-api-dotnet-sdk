
# Customer Entity

Represents a customer

*This model accepts additional fields of type object.*

## Structure

`CustomerEntity`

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
| `CustomerId` | `string` | Optional | Long-term persistent identity of the customer. This identity must be unique to the owning institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `Type` | [`BusinessOrConsumerType?`](../../doc/models/business-or-consumer-type.md) | Optional | Type of entity. One of BUSINESS or CONSUMER |
| `Name` | [`CustomerNameEntity`](../../doc/models/customer-name-entity.md) | Optional | The customer's name |
| `BusinessCustomer` | [`BusinessCustomerEntity`](../../doc/models/business-customer-entity.md) | Optional | The business customer information, only used if 'type' is 'BUSINESS'. |
| `CustomerStartDate` | `DateTime?` | Optional | The customer's start date at the financial institution |
| `LastActivityDate` | `DateTime?` | Optional | The customer's date of last account activity at the financial institution |
| `Accounts` | [`List<CustomerToAccountRelationshipEntity>`](../../doc/models/customer-to-account-relationship-entity.md) | Optional | List of accounts related to this customer |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "dateOfBirth": "2021-07-15",
  "customerStartDate": "2021-07-15",
  "lastActivityDate": "2021-07-15",
  "emails": [
    "emails9",
    "emails0"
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
    }
  ],
  "taxId": "taxId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

