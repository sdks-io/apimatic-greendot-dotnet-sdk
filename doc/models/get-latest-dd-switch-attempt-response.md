
# Get Latest Dd Switch Attempt Response

Represents the response returned after retrieving the latest direct deposit switch attempt for an account.
Contains the most recent switch attempt details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetLatestDdSwitchAttemptResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LatestSwitch` | [`SwitchAttempt`](../../doc/models/switch-attempt.md) | Optional | Represents the details of a direct deposit switch attempt, including identifiers, vendor information, status, and event history. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "latestSwitch": {
    "referenceNumber": "referenceNumber6",
    "id": "id2",
    "vendor": "vendor8",
    "vendorReference": "vendorReference0",
    "amount": "amount4"
  },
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

