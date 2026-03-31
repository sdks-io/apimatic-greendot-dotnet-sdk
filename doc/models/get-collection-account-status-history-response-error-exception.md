
# Get Collection Account Status History Response Error Exception

Represents the response containing the status history of a collection account, including account identifiers, flags for account actions, and a list of status history entries.
Inherits standard response metadata and details from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCollectionAccountStatusHistoryResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `Guid?` | Optional | Gets or sets the unique identifier for the collection account. |
| `HasSentToTrueAccord` | `bool?` | Optional | Gets or sets a value indicating whether the account has been sent to TrueAccord. |
| `CeaseAndDesist` | `bool?` | Optional | Gets or sets a value indicating whether a cease and desist has been applied to the account. |
| `RecalledWithNoPayment` | `bool?` | Optional | Gets or sets a value indicating whether the account was recalled with no payment. |
| `CollectionAccountStatusHistories` | [`List<CollectionAccountStatusHistory>`](../../doc/models/collection-account-status-history.md) | Optional | Gets or sets the list of status history entries for the collection account. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountIdentifier": "00001c40-0000-0000-0000-000000000000",
  "hasSentToTrueAccord": false,
  "ceaseAndDesist": false,
  "recalledWithNoPayment": false,
  "collectionAccountStatusHistories": [
    {
      "collectionAccountStatus": "Sent",
      "collectionAccountStatusChangeDate": "2016-03-13T12:52:32.123Z",
      "collectionAccountStatusDescription": "collectionAccountStatusDescription2"
    },
    {
      "collectionAccountStatus": "Sent",
      "collectionAccountStatusChangeDate": "2016-03-13T12:52:32.123Z",
      "collectionAccountStatusDescription": "collectionAccountStatusDescription2"
    },
    {
      "collectionAccountStatus": "Sent",
      "collectionAccountStatusChangeDate": "2016-03-13T12:52:32.123Z",
      "collectionAccountStatusDescription": "collectionAccountStatusDescription2"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

