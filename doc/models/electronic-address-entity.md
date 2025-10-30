
# Electronic Address Entity

Electronic address details

*This model accepts additional fields of type object.*

## Structure

`ElectronicAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmailAddressText` | `string` | Optional | Value of the email address |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "emailAddressText": "emailAddressText4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

