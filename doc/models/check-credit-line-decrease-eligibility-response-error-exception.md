
# Check Credit Line Decrease Eligibility Response Error Exception

Represents the response for checking eligibility to decrease a credit line.
Contains information about eligibility and the allowed decrease amount.

*This model accepts additional fields of type object.*

## Structure

`CheckCreditLineDecreaseEligibilityResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsEligible` | `bool?` | Optional | Indicates whether the credit line decrease is eligible. |
| `DecreaseAmount` | `int?` | Optional | The amount by which the credit line can be decreased if eligible. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "isEligible": false,
  "decreaseAmount": 126,
  "responseDetails": [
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

