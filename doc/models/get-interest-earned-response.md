
# Get Interest Earned Response

Represents the response for an interest earned query.

## Structure

`GetInterestEarnedResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InterestEarned` | `double?` | Optional | The total amount of interest earned. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "interestEarned": 4.48,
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

