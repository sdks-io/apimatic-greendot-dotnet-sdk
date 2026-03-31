
# Get Purses Response Error Exception

Represents the response returned after retrieving all purses for an account.
Contains a list of purses, balances, and transfer status.

*This model accepts additional fields of type object.*

## Structure

`GetPursesResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Purses` | [`List<Purse>`](../../doc/models/purse.md) | Optional | The array of purses for the account. |
| `SccBalance` | [`SccBalance`](../../doc/models/scc-balance.md) | Optional | Represents the SCC (Secondary Credit Card) balance details for an account.<br>Contains available credit, total credit, posted balance, and funding status.<br>Used to provide credit and funding information for SCC-enabled accounts within a partner program. |
| `PurseBalanceTransferStatus` | [`PurseBalanceTransferStatus?`](../../doc/models/purse-balance-transfer-status.md) | Optional | The transfer status for purse balances, if applicable. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "purses": [
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    },
    {
      "purseIdentifier": "purseIdentifier2",
      "purseType": "purseType0",
      "purseDescription": "purseDescription2",
      "availableBalance": 134.24,
      "ledgerBalance": 70.12
    }
  ],
  "sccBalance": {
    "availableCredit": 143.0,
    "totalCredit": 175.14,
    "postedBalance": 166.22,
    "fundingStatus": "Funded"
  },
  "purseBalanceTransferStatus": "Succeed",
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

