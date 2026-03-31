
# Add Program Interest Rate Tier Response

Represents the response returned after adding a program interest rate tier.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to convey the outcome of the add operation, including status and any relevant messages.

## Structure

`AddProgramInterestRateTierResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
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

