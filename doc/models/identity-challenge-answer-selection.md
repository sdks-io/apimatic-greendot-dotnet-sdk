
# Identity Challenge Answer Selection

Represents a user's answer selection for an identity challenge question.
Used in KYC and identity verification flows to submit responses to out-of-wallet (OOW) or challenge questions.

## Structure

`IdentityChallengeAnswerSelection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `QuestionId` | `int?` | Optional | The unique identifier of the challenge question being answered.<br>Used to correlate the answer with the specific question presented to the user. |
| `AnswerId` | `int?` | Optional | The unique identifier of the selected answer for the challenge question.<br>Used to indicate the user's chosen response for verification. |

## Example (as JSON)

```json
{
  "questionId": 238,
  "answerId": 250
}
```

