
# Check Credit Line Increase Eligibility Response Error Exception

Represents the response for checking eligibility for a credit line increase.
Inherits from Gd.Bos.DataTransfer.Response.ResponseBase and includes a flag indicating eligibility.

*This model accepts additional fields of type object.*

## Structure

`CheckCreditLineIncreaseEligibilityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsEligible` | `bool?` | Optional | Gets or sets a value indicating whether the customer is eligible for a credit line increase. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "isEligible": false,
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

