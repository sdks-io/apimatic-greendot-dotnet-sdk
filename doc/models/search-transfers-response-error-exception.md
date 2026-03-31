
# Search Transfers Response Error Exception

Search Transfers Response – Represents the response returned after searching for transfers associated with a customer profile in global fund transfer operations.
Provides paginated transfer results, including transfer details, fee breakdowns, and metadata about the result set.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`SearchTransfersResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PageNumber` | `int?` | Optional | The current page number of the paginated transfer results. |
| `PageSize` | `int?` | Optional | The number of transfer records per page. |
| `TotalPages` | `int?` | Optional | The total number of pages available for the search results. |
| `TotalRecords` | `int?` | Optional | The total number of transfer records matching the search criteria. |
| `Transfers` | [`List<SearchTransfer>`](../../doc/models/search-transfer.md) | Optional | The list of transfer records for the current page.<br>Each Gd.Bos.DataTransfer.Response.SearchTransfer contains detailed information about a transfer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "pageNumber": 16,
  "pageSize": 212,
  "totalPages": 192,
  "totalRecords": 238,
  "transfers": [
    {
      "transferId": "transferId2",
      "customerToken": "customerToken2",
      "transferStatus": "transferStatus8",
      "transferStatusReason": "transferStatusReason4",
      "transactionDate": "2016-03-13T12:52:32.123Z"
    },
    {
      "transferId": "transferId2",
      "customerToken": "customerToken2",
      "transferStatus": "transferStatus8",
      "transferStatusReason": "transferStatusReason4",
      "transactionDate": "2016-03-13T12:52:32.123Z"
    },
    {
      "transferId": "transferId2",
      "customerToken": "customerToken2",
      "transferStatus": "transferStatus8",
      "transferStatusReason": "transferStatusReason4",
      "transactionDate": "2016-03-13T12:52:32.123Z"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

