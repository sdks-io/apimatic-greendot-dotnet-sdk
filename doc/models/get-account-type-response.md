
# Get Account Type Response

Represents the response containing the account type information for a specific account.

## Structure

`GetAccountTypeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | The account type, indicating the BIN category (e.g., Prepaid, Debit, Business Debit, Credit, Gift, NonNetwork, Legacy, Pseudo). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "accountType": "Prepaid",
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

