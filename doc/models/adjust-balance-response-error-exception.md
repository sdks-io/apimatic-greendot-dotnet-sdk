
# Adjust Balance Response Error Exception

Represents the response returned after processing a balance adjustment request.
Contains the adjustment status, status reason, and adjustment identifier.
Used to communicate the result of a credit, debit, or reversal operation on an account.

*This model accepts additional fields of type object.*

## Structure

`AdjustBalanceResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdjustmentStatus` | `string` | Optional | The status of the adjustment (e.g., "pending", "completed", "failed"). |
| `AdjustmentStatusReason` | `string` | Optional | The reason for the current adjustment status, if applicable. |
| `AdjustmentIdentifier` | `string` | Optional | The unique identifier for the adjustment request. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "adjustmentStatus": "adjustmentStatus2",
  "adjustmentStatusReason": "adjustmentStatusReason4",
  "adjustmentIdentifier": "adjustmentIdentifier6",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

