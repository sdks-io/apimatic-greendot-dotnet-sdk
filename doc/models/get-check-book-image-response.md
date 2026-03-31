
# Get Check Book Image Response

Represents the response returned after retrieving checkbook images for a specific request.
Contains the requested image faces, fetch statuses, and a list of checkbook images.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetCheckBookImageResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestedImageFaces` | [`RequestedImageFaces?`](../../doc/models/requested-image-faces.md) | Optional | The type of image faces requested (e.g., front, rear, both).<br>Uses Gd.Bos.DataTransfer.Enums.ImageFaceType to specify which faces of the check were requested. |
| `ImageFetchStatuses` | [`ImageFetchStatuses?`](../../doc/models/image-fetch-statuses.md) | Optional | The status of the image fetch operation (e.g., none, front, rear, both).<br>Uses Gd.Bos.DataTransfer.Enums.ImageFetchStatus to indicate which images were successfully fetched. |
| `Images` | [`List<CheckBookImage>`](../../doc/models/check-book-image.md) | Optional | The list of checkbook images returned by the operation.<br>Each Gd.Bos.DataTransfer.CheckBookImage includes the fulfillment key, face type, and image data. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "requestedImageFaces": "both",
  "imageFetchStatuses": 2,
  "images": [
    {
      "checkFulfillmentKey": 128,
      "faceType": "rear",
      "data": "data2"
    },
    {
      "checkFulfillmentKey": 128,
      "faceType": "rear",
      "data": "data2"
    },
    {
      "checkFulfillmentKey": 128,
      "faceType": "rear",
      "data": "data2"
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

