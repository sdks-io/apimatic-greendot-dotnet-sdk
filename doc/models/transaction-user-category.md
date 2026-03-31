
# Transaction User Category

Represents a summary of transactions grouped by user-defined category.
Contains the total amount, category description, category key, and user category type.
Used in user category summary responses and related operations.

## Structure

`TransactionUserCategory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `double?` | Optional | The total monetary amount for all transactions in this user category. |
| `UserCategoryDescription` | `string` | Optional | The description of the user-defined category. |
| `UserCategoryKey` | `int?` | Optional | The unique key identifying the user category type. |
| `UserCategory` | [`UserCategory?`](../../doc/models/user-category.md) | Optional | The user category type, represented by the Gd.Bos.DataTransfer.TransactionUserCategory.UserCategory enum (e.g., "Gas", "Groceries"). |

## Example (as JSON)

```json
{
  "userCategoryDescription": "Gas",
  "userCategoryKey": 1,
  "userCategory": "Gas",
  "totalAmount": 138.5
}
```

