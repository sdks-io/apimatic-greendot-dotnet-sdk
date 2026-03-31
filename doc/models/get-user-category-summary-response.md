
# Get User Category Summary Response

Represents the response returned after retrieving a summary of user-categorized transactions.
Contains a list of user categories and the total amount for all categorized transactions.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetUserCategorySummaryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserCategories` | [`List<TransactionUserCategory>`](../../doc/models/transaction-user-category.md) | Optional | The list of user categories, each summarizing transactions by user-defined category.<br>Each Gd.Bos.DataTransfer.TransactionUserCategory includes category details and associated transaction data. |
| `TotalAmount` | `double?` | Optional | The total amount for all categorized transactions in the summary. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "userCategories": [
    {
      "totalAmount": 100.1,
      "userCategoryDescription": "userCategoryDescription0",
      "userCategoryKey": 56,
      "userCategory": "General"
    },
    {
      "totalAmount": 100.1,
      "userCategoryDescription": "userCategoryDescription0",
      "userCategoryKey": 56,
      "userCategory": "General"
    }
  ],
  "totalAmount": 193.38,
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    },
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ]
}
```

