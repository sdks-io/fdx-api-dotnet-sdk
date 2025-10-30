
# Party Group Entity

Entity that allows payment initiation parties to be grouped using
specific business rules. Each payment initiation party can belong to
many groups.

*This model accepts additional fields of type object.*

## Structure

`PartyGroupEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GroupId` | `string` | Optional | Unique identifier of a group of payment initiation parties<br><br>**Constraints**: *Maximum Length*: `256` |
| `Name` | `string` | Optional | Associated name with the group of payment initiation parties |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "groupId": "groupId0",
  "name": "name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

