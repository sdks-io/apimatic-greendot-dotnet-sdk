
# Get Credit Line Range Response

Represents the response returned after retrieving the eligible credit line range for an account.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.
Contains the minimum and maximum credit line amounts, as well as the income and expense data used in the calculation.
Used to communicate the calculated credit line range and the financial context for the account.

## Structure

`GetCreditLineRangeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MinCreditLine` | `int?` | Optional | The minimum eligible credit line amount for the account. |
| `MaxCreditLine` | `int?` | Optional | The maximum eligible credit line amount for the account. |
| `Income` | `double?` | Optional | The user's monthly income amount used in the credit line calculation. |
| `IncomeFrequency` | `string` | Optional | The frequency of the income (e.g., "monthly", "weekly") used in the calculation. |
| `Expense` | `double?` | Optional | The user's monthly expense amount used in the credit line calculation. |
| `ExpenseFrequency` | `string` | Optional | The frequency of the expense (e.g., "monthly", "weekly") used in the calculation. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "minCreditLine": 0,
  "maxCreditLine": 226,
  "income": 84.54,
  "incomeFrequency": "incomeFrequency6",
  "expense": 177.8
}
```

