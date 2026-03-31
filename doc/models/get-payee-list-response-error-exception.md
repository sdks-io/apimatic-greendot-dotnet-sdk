
# Get Payee List Response Error Exception

Get Payee List Response – Contains a list of all payees associated with a specific account.
Used to provide detailed information about each payee, including status, type, name, address, and contact details.

*This model accepts additional fields of type object.*

## Structure

`GetPayeeListResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Payees` | [`List<PayeeDetail>`](../../doc/models/payee-detail.md) | Optional | The list of payee details for the account.<br>Each item contains information such as payee identifier, status, type, name, address, and contact information. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payees": [
    {
      "payeeIdentifier": "payeeIdentifier6",
      "payeeStatus": "active",
      "payeeType": "person",
      "name": "name8",
      "nickName": "nickName6"
    }
  ],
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

