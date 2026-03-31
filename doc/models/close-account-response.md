
# Close Account Response

Represents the response for a close account operation.

## Structure

`CloseAccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Account` | [`CloseAccount`](../../doc/models/close-account.md) | Optional | Contains details about the closed account after a close operation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "account": {
    "status": "status2",
    "statusReason": "statusReason6",
    "kycPendingGate": "kycPendingGate6"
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
    }
  ]
}
```

