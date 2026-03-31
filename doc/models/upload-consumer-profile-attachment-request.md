
# Upload Consumer Profile Attachment Request

Represents a request to upload an attachment to a user's consumer profile.
Contains the attachment type, file data, file extension, effective and expiration dates, and related identifiers.
Used in the Add Consumer Profile Attachment API to associate supporting documents (such as MLA or SCRA documents) with a consumer profile for compliance or verification purposes.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UploadConsumerProfileAttachmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AttachmentType` | [`AttachmentType?`](../../doc/models/attachment-type.md) | Optional | The type of attachment being uploaded (e.g., MLA document, SCRA document). |
| `Attachment` | `string` | Optional | The binary file data of the attachment (e.g., PDF, image) to be uploaded. |
| `AttachmentExtension` | `string` | Optional | The file extension of the attachment (e.g., "pdf", "jpg", "png"). |
| `EffectiveDate` | `DateTime?` | Optional | The date when the attachment becomes effective, if applicable. |
| `ExpirationDate` | `DateTime?` | Optional | The date when the attachment expires, if applicable. |
| `AccountIdentifier` | `string` | Optional | The unique identifier of the account associated with the consumer profile. |

## Example (as JSON)

```json
{
  "attachmentType": "MLADocument",
  "attachment": "attachment6",
  "attachmentExtension": "attachmentExtension0",
  "effectiveDate": "2016-03-13T12:52:32.123Z",
  "expirationDate": "2016-03-13T12:52:32.123Z"
}
```

