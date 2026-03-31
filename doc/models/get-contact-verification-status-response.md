
# Get Contact Verification Status Response

Represents the response containing the verification status of a contact.
Includes session identifier, verification status, contact type, and communication type.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetContactVerificationStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionIdentifier` | `string` | Optional | The unique identifier for the session associated with the contact verification request. |
| `ContactVerificationStatus` | `int?` | Optional | The status of the contact verification process. Null if not available. |
| `ContactType` | [`ContactType?`](../../doc/models/contact-type.md) | Optional | The type of contact being verified (e.g., phone, email). |
| `CommunicationType` | [`CommunicationType?`](../../doc/models/communication-type.md) | Optional | The communication method used for verification (e.g., SMS, email, voice call). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "sessionIdentifier": "sessionIdentifier0",
  "contactVerificationStatus": 124,
  "contactType": "phone",
  "communicationType": "voiceCall",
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

