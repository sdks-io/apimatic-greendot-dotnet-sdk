
# Update Recipient Request

Represents a request to update recipient information for a consumer profile.
Contains recipient status, nickname, resource and program identifiers, and the directory key.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateRecipientRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConsumerProfileDirectoryKey` | `long?` | Optional | The unique directory key for the consumer profile associated with the recipient. |
| `RecipientStatus` | `string` | Optional | The status of the recipient. |
| `NickName` | `string` | Optional | The nickname assigned to the recipient. |
| `ResourceId` | `string` | Optional | The unique resource identifier associated with the recipient. |
| `ProgramCode` | `string` | Optional | The program code associated with the request, used for routing and business context. |

## Example (as JSON)

```json
{
  "consumerProfileDirectoryKey": 76,
  "recipientStatus": "recipientStatus2",
  "nickName": "nickName4",
  "resourceId": "resourceId0",
  "programCode": "programCode0"
}
```

