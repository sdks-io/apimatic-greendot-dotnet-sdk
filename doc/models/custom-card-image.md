
# Custom Card Image

Represents a custom card image returned in a response.
Contains image status, reason, thumbnail data, and a unique image identifier.

## Structure

`CustomCardImage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ImageStatus` | `string` | Optional | The current status of the custom card image (e.g., "Active", "Rejected", "Pending"). |
| `StatusReason` | `string` | Optional | The reason or description for the current image status. |
| `ThumbNail` | `string` | Optional | The thumbnail image data for the custom card image. |
| `CustomCardImageIdentifier` | `string` | Required | The unique identifier for the custom card image. |

## Example (as JSON)

```json
{
  "imageStatus": "imageStatus6",
  "statusReason": "statusReason4",
  "thumbNail": "thumbNail6",
  "customCardImageIdentifier": "customCardImageIdentifier6"
}
```

