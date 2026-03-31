
# Identity Challenge Answer Choice

Represents a possible answer choice for an identity challenge question.
Contains the answer ID and display content.
Used in KYC and identity verification flows to present selectable options for challenge questions and collect user responses.

## Structure

`IdentityChallengeAnswerChoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AnswerId` | `int?` | Optional | The unique identifier of the answer choice.<br>Used to correlate the user's selection with backend validation and scoring. |
| `Content` | `string` | Optional | The display content of the answer choice presented to the user.<br>Example: an address, date, or other relevant information. |

## Example (as JSON)

```json
{
  "answerId": 38,
  "content": "content4"
}
```

