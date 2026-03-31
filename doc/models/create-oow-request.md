
# Create Oow Request

Represents a request to submit out-of-wallet (OOW) answers for KYC verification.

## Structure

`CreateOowRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdentityChallengeAnswerSelections` | [`List<IdentityChallengeAnswerSelection>`](../../doc/models/identity-challenge-answer-selection.md) | Optional | The list of answer selections for OOW questions. |

## Example (as JSON)

```json
{
  "identityChallengeAnswerSelections": [
    {
      "questionId": 196,
      "answerId": 208
    },
    {
      "questionId": 196,
      "answerId": 208
    }
  ]
}
```

