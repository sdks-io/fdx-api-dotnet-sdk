
# Payment Method System Proprietary

Proprietary identifier of the external clearing system when the payment rail is not part of the ISO 20022 scope

*This model accepts additional fields of type object.*

## Structure

`PaymentMethodSystemProprietary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExternalClearingSystemIdentification1Proprietary` | `string` | Optional | For few examples where the payment rail is not part of the ISO 20022 scope |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "externalClearingSystemIdentification1Proprietary": "externalClearingSystemIdentification1Proprietary0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

