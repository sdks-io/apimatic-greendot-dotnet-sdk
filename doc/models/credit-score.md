
# Credit Score

Represents a user's credit score record for a specific date.
Contains the credit score value, the date it was updated, and any associated reason codes explaining the score.
Used to provide a historical view of credit score changes and the factors influencing those changes for compliance, risk assessment, or user reporting.

## Structure

`CreditScore`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UpdatedDate` | `string` | Optional | The date when the credit score was last updated, typically in ISO 8601 format (e.g., "YYYY-MM-DD"). |
| `Score` | `string` | Optional | The credit score value as of the updated date. |
| `ReasonCodes` | `List<string>` | Optional | An array of reason codes providing explanations or factors that contributed to the credit score. |

## Example (as JSON)

```json
{
  "updatedDate": "updatedDate0",
  "score": "score6",
  "reasonCodes": [
    "reasonCodes0"
  ]
}
```

