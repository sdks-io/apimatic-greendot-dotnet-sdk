
# Get Credit Scores Response Error Exception

Represents the response returned after retrieving a user's credit scores for a specified period.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains an array of credit scores and detailed credit score range information.
Used to communicate the user's credit score history and related details for compliance, risk assessment, or user reporting.

*This model accepts additional fields of type object.*

## Structure

`GetCreditScoresResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreditScores` | [`List<CreditScore>`](../../doc/models/credit-score.md) | Optional | An array of credit score records, each containing the score, update date, and reason codes. |
| `CreditScoreDetail` | [`CreditScoreDetail`](../../doc/models/credit-score-detail.md) | Optional | Represents detailed information about the credit score range.<br>Contains the minimum and maximum possible credit scores for the scoring model or reporting period.<br>Used to provide context for interpreting a user's credit score within the possible range. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "creditScores": [
    {
      "updatedDate": "updatedDate2",
      "score": "score8",
      "reasonCodes": [
        "reasonCodes2",
        "reasonCodes3",
        "reasonCodes4"
      ]
    },
    {
      "updatedDate": "updatedDate2",
      "score": "score8",
      "reasonCodes": [
        "reasonCodes2",
        "reasonCodes3",
        "reasonCodes4"
      ]
    },
    {
      "updatedDate": "updatedDate2",
      "score": "score8",
      "reasonCodes": [
        "reasonCodes2",
        "reasonCodes3",
        "reasonCodes4"
      ]
    }
  ],
  "creditScoreDetail": {
    "minScore": 172,
    "maxScore": 200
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

