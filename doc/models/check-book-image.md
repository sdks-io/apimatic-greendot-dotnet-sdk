
# Check Book Image

Represents a check image associated with a checkbook fulfillment.
Contains the fulfillment key, image face type, and image data.
Used in checkbook image responses and related operations.

## Structure

`CheckBookImage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CheckFulfillmentKey` | `long?` | Optional | The unique key identifying the check fulfillment associated with this image. |
| `FaceType` | [`FaceType?`](../../doc/models/face-type.md) | Optional | The face type of the check image (front, rear, or both).<br>Uses Gd.Bos.DataTransfer.Enums.ImageFaceType to specify which side(s) of the check are represented. |
| `Data` | `string` | Optional | The binary image data for the check image. |

## Example (as JSON)

```json
{
  "checkFulfillmentKey": 188,
  "faceType": "front",
  "data": "data2"
}
```

