
# Healthz Version Response

*This model accepts additional fields of type object.*

## Structure

`HealthzVersionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | - |
| `TotalDuration` | `string` | Optional | - |
| `Entries` | [`Dictionary<string, Entries>`](../../doc/models/entries.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": "Healthy",
  "entries": {
    "Version": {
      "version": "170.0-rc1",
      "data": {
        "key1": "val1",
        "key2": "val2"
      },
      "duration": "duration6",
      "status": "status8",
      "tags": [
        "tags5",
        "tags6"
      ]
    }
  },
  "totalDuration": "totalDuration2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

