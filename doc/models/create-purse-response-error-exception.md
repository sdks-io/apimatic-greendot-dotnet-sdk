
# Create Purse Response Error Exception

Represents the response returned after creating a new purse.
Contains the created purse details.

*This model accepts additional fields of type object.*

## Structure

`CreatePurseResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Purse` | [`Purse`](../../doc/models/purse.md) | Optional | Represents a purse (sub-account or balance container) associated with a user's account.<br>Contains identifiers, type, balances, status, goal information, interest details, and display attributes.<br>Used to provide detailed information about each purse, including available and ledger balances, status, and configuration for savings, spending, or other financial goals. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "purse": {
    "purseIdentifier": "purseIdentifier0",
    "purseType": "purseType8",
    "purseDescription": "purseDescription0",
    "availableBalance": 6.46,
    "ledgerBalance": 198.34
  },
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

