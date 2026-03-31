
# Scc Creation Data

Represents the data required to create a Secure Credit Card (SCC) account,
including income, expense, and associated DDA account information.
Used during SCC enrollment to determine eligibility and credit line.

## Structure

`SccCreationData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Income` | `double?` | Optional | The applicant's total income amount. |
| `IncomeFrequency` | `string` | Optional | The frequency of the applicant's income (e.g., "Monthly", "Weekly"). |
| `Expense` | `double?` | Optional | The applicant's total expense amount. |
| `ExpenseFrequency` | `string` | Optional | The frequency of the applicant's expenses (e.g., "Monthly", "Weekly"). |
| `DdaAccountIdentifier` | `Guid?` | Optional | The unique identifier (GUID) of the associated DDA (Demand Deposit Account) for the SCC. |

## Example (as JSON)

```json
{
  "income": 39.86,
  "incomeFrequency": "incomeFrequency4",
  "expense": 222.48,
  "expenseFrequency": "expenseFrequency2",
  "ddaAccountIdentifier": "00001e74-0000-0000-0000-000000000000"
}
```

