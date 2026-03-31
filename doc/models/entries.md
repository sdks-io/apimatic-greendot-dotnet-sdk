
# Entries

*This model accepts additional fields of type object.*

## Structure

`Entries`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `object` | Optional | - |
| `Duration` | `string` | Optional | - |
| `Status` | `string` | Optional | - |
| `Tags` | `List<string>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "data": {
    "key1": "val1",
    "key2": "val2"
  },
  "duration": "duration2",
  "status": "status2",
  "tags": [
    "tags1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

