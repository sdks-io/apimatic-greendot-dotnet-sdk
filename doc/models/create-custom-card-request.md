
# Create Custom Card Request

Represents a request to create a custom card.
Contains image data for the card and the user identifier context.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateCustomCardRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ImageData` | `string` | Optional | The image data for the custom card, typically as a byte array. |

## Example (as JSON)

```json
{
  "imageData": "imageData2"
}
```

