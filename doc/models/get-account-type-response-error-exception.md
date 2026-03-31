
# Get Account Type Response Error Exception

Represents the response containing the account type information for a specific account.

*This model accepts additional fields of type object.*

## Structure

`GetAccountTypeResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | The account type, indicating the BIN category (e.g., Prepaid, Debit, Business Debit, Credit, Gift, NonNetwork, Legacy, Pseudo). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accountType": "Legacy",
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

