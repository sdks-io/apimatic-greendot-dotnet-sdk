
# Create Guest Verification Response

Represents the response returned after creating a guest verification (payee).

## Structure

`CreateGuestVerificationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GuestVerificationStatus` | [`GuestVerificationStatus`](../../doc/models/guest-verification-status.md) | Optional | Represents the status of a guest verification process. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "guestVerificationStatus": {
    "ofacStatus": "ofacStatus6",
    "verificationStatus": "verificationStatus6"
  },
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

