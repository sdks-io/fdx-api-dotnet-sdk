
# Payment Initiation Party Method Create Response Entity

Registration between a payment initiation party and a Payment Method

*This model accepts additional fields of type object.*

## Structure

`PaymentInitiationPartyMethodCreateResponseEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RegistrationId` | `string` | Optional | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "registrationId": "registrationId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

