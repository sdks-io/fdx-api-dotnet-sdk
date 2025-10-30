
# Consent Grant Resource Entity

Entity of permissioned resources

*This model accepts additional fields of type object.*

## Structure

`ConsentGrantResourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResourceType` | [`ConsentResourceType3`](../../doc/models/consent-resource-type-3.md) | Required | Type of resource to be permissioned |
| `ResourceId` | `string` | Required | Identifier of resource to be permissioned<br><br>**Constraints**: *Maximum Length*: `256` |
| `DataClusters` | [`List<DataCluster>`](../../doc/models/data-cluster.md) | Required | Names of clusters of data elements permissioned<br><br>**Constraints**: *Minimum Items*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "resourceType": "DOCUMENT",
  "resourceId": "resourceId4",
  "dataClusters": [
    "BILLS"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

