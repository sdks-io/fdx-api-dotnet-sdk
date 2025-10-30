
# Payment Initiation Party Contact Method Entity

A contact method for a payment initiation party.

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartyContactMethodEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`ContactPreferencesType2?`](../../doc/models/contact-preferences-type-2.md) | Optional | Type of the contact preference |
| `Address` | [`PaymentInitiationPartyContactMethodEntityAddress`](../../doc/models/containers/payment-initiation-party-contact-method-entity-address.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "FAX",
  "address": {
    "emailAddressText": "emailAddressText4",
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

