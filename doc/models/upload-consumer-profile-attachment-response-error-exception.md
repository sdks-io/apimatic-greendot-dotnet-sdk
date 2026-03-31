
# Upload Consumer Profile Attachment Response Error Exception

Represents the response returned after uploading an attachment to a consumer profile.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the response header and a list of response details describing the outcome of the upload operation, including status codes and messages.
Used to confirm the result of a consumer profile attachment upload and provide any relevant status or error information.

*This model accepts additional fields of type object.*

## Structure

`UploadConsumerProfileAttachmentResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

