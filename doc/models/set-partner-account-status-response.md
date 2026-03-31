
# Set Partner Account Status Response

Represents the response for a partner account status update operation.

## Structure

`SetPartnerAccountStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusReasons` | `List<string>` | Optional | The list of reasons for the current account status (e.g., compliance, fraud, or operational reasons). |
| `Status` | `string` | Optional | The current status or required cure action for the partner account (e.g., "restricted", "normal", "none"). |
| `KycPendingGate` | `string` | Optional | The name or code of any pending KYC (Know Your Customer) gate, or "none" if no gates are pending. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "statusReasons": [
    "statusReasons0",
    "statusReasons1",
    "statusReasons2"
  ],
  "status": "status8",
  "kycPendingGate": "kycPendingGate6",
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

