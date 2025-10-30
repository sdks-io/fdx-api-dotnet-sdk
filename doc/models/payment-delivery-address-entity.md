
# Payment Delivery Address Entity

A single location for a party. A party (e.g. Branch) can have multiple registered
locations; street addresses, email addresses and/or telephone numbers

*This model accepts additional fields of type object.*

## Structure

`PaymentDeliveryAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`DeliveryAddressType?`](../../doc/models/delivery-address-type.md) | Optional | Type of delivery address |
| `Address` | [`PaymentDeliveryAddressEntityAddress`](../../doc/models/containers/payment-delivery-address-entity-address.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "HOME",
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

