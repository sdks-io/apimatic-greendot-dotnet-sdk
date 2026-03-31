
# Healthz Validate 503 Error Exception

*This model accepts additional fields of type object.*

## Structure

`HealthzValidate503ErrorException`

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
  "status": "Unhealthy",
  "totalDuration": "00:00:01.7586185",
  "entries": {
    "ACI-GetAccountDetail": {
      "data": {},
      "duration": "00:00:00.2625794",
      "status": "Healthy",
      "tags": [
        "validate"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "GetEnrollment": {
      "data": {},
      "duration": "00:00:01.7575155",
      "status": "Healthy",
      "tags": [
        "validate"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

