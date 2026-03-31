
# Get Categoried Transaction Response

Represents the response returned after retrieving user-categorized transactions.
Contains a list of transactions with user-defined categories.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetCategoriedTransactionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoriedTransactions` | [`List<CategoriedTransaction>`](../../doc/models/categoried-transaction.md) | Optional | The list of transactions with user-defined categories.<br>Each Gd.Bos.DataTransfer.CategoriedTransaction includes the transaction identifier and assigned user category. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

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
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

