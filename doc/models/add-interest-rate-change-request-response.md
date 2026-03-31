
# Add Interest Rate Change Request Response

Represents the response returned after processing a request to add an interest rate change.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to convey the outcome of the add interest rate change operation, including status codes and messages.

## Structure

`AddInterestRateChangeRequestResponse`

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
    }
  ]
}
```

