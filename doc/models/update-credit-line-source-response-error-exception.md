
# Update Credit Line Source Response Error Exception

Represents the response returned after updating the income and expense sources for an account's credit line evaluation.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the minimum and maximum eligible credit line amounts recalculated based on the updated financial data.
Used to communicate the new credit line range available to the account after updating income and expense information.

*This model accepts additional fields of type object.*

## Structure

`UpdateCreditLineSourceResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MinCreditLine` | `int?` | Optional | The minimum eligible credit line amount for the account after the update. |
| `MaxCreditLine` | `int?` | Optional | The maximum eligible credit line amount for the account after the update. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "minCreditLine": 210,
  "maxCreditLine": 16,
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

