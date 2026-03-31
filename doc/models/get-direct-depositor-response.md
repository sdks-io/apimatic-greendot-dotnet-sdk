
# Get Direct Depositor Response

## Structure

`GetDirectDepositorResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DirectDepositReviewKey` | `string` | Optional | - |
| `DirectDepositorName` | `string` | Optional | - |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "directDepositReviewKey": "directDepositReviewKey2",
  "directDepositorName": "directDepositorName4",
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

