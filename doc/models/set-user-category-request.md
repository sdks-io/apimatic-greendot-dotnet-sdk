
# Set User Category Request

Represents a request to set user-defined categories for transactions.
Contains the account identifier and a list of categorized transactions to update.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`SetUserCategoryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoriedTransactions` | [`List<CategoriedTransaction>`](../../doc/models/categoried-transaction.md) | Optional | The list of transactions with user-defined categories to be set or updated.<br>Each Gd.Bos.DataTransfer.CategoriedTransaction contains transaction details and the assigned category. |

## Example (as JSON)

```json
{
  "categoriedTransactions": [
    {
      "transactionIdentifier": "transactionIdentifier4",
      "userCategory": "userCategory8"
    },
    {
      "transactionIdentifier": "transactionIdentifier4",
      "userCategory": "userCategory8"
    },
    {
      "transactionIdentifier": "transactionIdentifier4",
      "userCategory": "userCategory8"
    }
  ]
}
```

