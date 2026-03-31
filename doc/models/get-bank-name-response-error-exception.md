
# Get Bank Name Response Error Exception

Represents the response returned when retrieving the name of a bank based on a given identifier or routing number.
Contains the resolved bank name and inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.
Used to provide bank identification details in response to lookup or validation requests.

*This model accepts additional fields of type object.*

## Structure

`GetBankNameResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankName` | `string` | Optional | The name of the bank associated with the provided identifier or routing number. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "bankName": "bankName8",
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

