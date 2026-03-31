
# Categoried Transaction

Represents a transaction with a user-defined category.
Contains the transaction identifier and the assigned user category.
Used in requests to set or update transaction categories for an account.

## Structure

`CategoriedTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIdentifier` | `string` | Optional | The unique identifier for the transaction to be categorized. |
| `UserCategory` | `string` | Optional | The user-defined category assigned to the transaction (e.g., "Groceries", "Utilities", "Travel"). |

## Example (as JSON)

```json
{
  "transactionIdentifier": "transactionIdentifier2",
  "userCategory": "userCategory0"
}
```

