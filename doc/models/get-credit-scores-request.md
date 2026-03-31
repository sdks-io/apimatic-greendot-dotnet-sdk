
# Get Credit Scores Request

Represents a request to retrieve a user's credit scores for a specified date range.
Contains the account and user identifiers, as well as the start and end dates for the credit score query.
Used in the Get Credit Scores API to fetch credit score history or point-in-time scores for compliance, risk assessment, or user reporting.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`GetCreditScoresRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `string` | Optional | The start date (inclusive) for the credit score query, typically in ISO 8601 format (e.g., "YYYY-MM-DD"). |
| `EndDate` | `string` | Optional | The end date (inclusive) for the credit score query, typically in ISO 8601 format (e.g., "YYYY-MM-DD"). |

## Example (as JSON)

```json
{
  "startDate": "startDate0",
  "endDate": "endDate2"
}
```

