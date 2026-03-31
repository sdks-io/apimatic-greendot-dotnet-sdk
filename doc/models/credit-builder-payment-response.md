
# Credit Builder Payment Response

## Structure

`CreditBuilderPaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Required | Required : TransferIdentifier<br><br>**Constraints**: *Minimum Length*: `1` |
| `TransferStatus` | `string` | Optional | Required : Transfer status |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier6",
  "transferStatus": "transferStatus2",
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

