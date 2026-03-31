
# Update Credit Line Source Request

Represents a request to update the income and expense sources for an account's credit line evaluation.
Contains the account identifier, income and expense amounts, and their respective frequencies.
Used in the Update Credit Line Source API to provide or update financial data that determines the eligible credit line for an account.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateCreditLineSourceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Income` | `double?` | Optional | The user's income amount to be used in credit line evaluation. Must be non-negative. |
| `IncomeFrequency` | `string` | Optional | The frequency of the income (e.g., "monthly", "weekly"). |
| `Expense` | `double?` | Optional | The user's expense amount to be used in credit line evaluation. Must be non-negative. |
| `ExpenseFrequency` | `string` | Optional | The frequency of the expense (e.g., "monthly", "weekly"). |

## Example (as JSON)

```json
{
  "income": 82.94,
  "incomeFrequency": "incomeFrequency6",
  "expense": 179.4,
  "expenseFrequency": "expenseFrequency0"
}
```

