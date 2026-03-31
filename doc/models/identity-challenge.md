
# Identity Challenge

Represents an identity challenge question presented to a user during KYC or identity verification flows.
Contains the question ID, question text, and a list of possible answer choices.
Used to verify user identity by presenting challenge questions and collecting user responses for regulatory compliance and fraud prevention.

## Structure

`IdentityChallenge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `QuestionId` | `int?` | Optional | The unique identifier of the challenge question.<br>Used to correlate the question with user responses and backend validation. |
| `QuestionText` | `string` | Optional | The text of the challenge question presented to the user.<br>Example: "Which of the following addresses have you lived at?" |
| `IdentityChallengeAnswerChoices` | [`List<IdentityChallengeAnswerChoice>`](../../doc/models/identity-challenge-answer-choice.md) | Optional | The list of possible answer choices for the challenge question.<br>Each answer choice includes an answer ID and display content. |

## Example (as JSON)

```json
{
  "questionId": 76,
  "questionText": "questionText6",
  "identityChallengeAnswerChoices": [
    {
      "answerId": 16,
      "content": "content6"
    },
    {
      "answerId": 16,
      "content": "content6"
    }
  ]
}
```

