
# Get All Recipients Response

Represents the response returned after retrieving all recipients.
Contains a list of recipient details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetAllRecipientsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Recipients` | [`List<GetAllRecipientsResponseDto>`](../../doc/models/get-all-recipients-response-dto.md) | Optional | The list of recipients returned by the operation.<br>Each recipient includes identification and contact details. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "recipients": [
    {
      "identifier": {
        "tokenname": "tokenname2",
        "firstname": "firstname0",
        "lastname": "lastname6",
        "phone": "phone2",
        "email": "email4"
      }
    },
    {
      "identifier": {
        "tokenname": "tokenname2",
        "firstname": "firstname0",
        "lastname": "lastname6",
        "phone": "phone2",
        "email": "email4"
      }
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
    }
  ]
}
```

