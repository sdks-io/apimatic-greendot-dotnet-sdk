
# Search Account Response Error Exception

Represents the response containing search results for accounts.

*This model accepts additional fields of type object.*

## Structure

`SearchAccountResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Accounts` | [`List<AccountSearchResult>`](../../doc/models/account-search-result.md) | Optional | The list of accounts matching the search criteria. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accounts": [
    {
      "accountIdentifier": "accountIdentifier2",
      "productKey": 246,
      "programCode": "programCode0",
      "partnerKey": 194,
      "accountStatusKey": 100
    }
  ],
  "responseDetails": [
    {
      "code": 38,
      "subCode": 96,
      "description": "description0",
      "url": "url4"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

