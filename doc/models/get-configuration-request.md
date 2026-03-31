
# Get Configuration Request

Represents a request to retrieve configuration data for a specific activity.
Contains activity details, contextual data, and URLs for success and error handling.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Activity` | `string` | Optional | The name or type of the activity for which configuration is being requested (e.g., "enrollment", "payment"). |
| `ActivityData` | `Dictionary<string, string>` | Optional | A dictionary of key-value pairs providing additional data or context for the activity. |
| `SuccessUrl` | `string` | Optional | The URL to redirect to or call upon successful completion of the activity. |
| `ErrorUrl` | `string` | Optional | The URL to redirect to or call if an error occurs during the activity. |

## Example (as JSON)

```json
{
  "activity": "activity6",
  "activityData": {
    "key0": "activityData5",
    "key1": "activityData6"
  },
  "successUrl": "successUrl4",
  "errorUrl": "errorUrl8"
}
```

