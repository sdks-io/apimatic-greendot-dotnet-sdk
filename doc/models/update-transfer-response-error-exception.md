
# Update Transfer Response Error Exception

UpdateTransferResponse

*This model accepts additional fields of type object.*

## Structure

`UpdateTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`UpdatedTranfer`](../../doc/models/updated-tranfer.md) | Optional | Represents the updated status of a transfer operation.<br>Contains the transfer status value, which reflects the current state of the transfer (e.g., "Pending", "Completed", "Failed").<br>Used to communicate or persist transfer status updates in API responses, workflows, or business logic. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "transferStatus": "transferStatus4"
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

