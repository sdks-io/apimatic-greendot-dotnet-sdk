
# Search Payee Response Error Exception

Search Payee Response – Contains the results of a payee directory search.
Used to provide a list of payees matching the search criteria, including merchant and person payees with relevant details.

*This model accepts additional fields of type object.*

## Structure

`SearchPayeeResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Payees` | [`List<Payee>`](../../doc/models/payee.md) | Optional | The list of payees matching the search criteria.<br>Each item contains payee details such as name, merchant ID, address, phone number, and merchant ZIP requirements. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payees": [
    {
      "name": "name8",
      "merchantId": "merchantId4",
      "merchantZipRequired": false,
      "address1": "address14",
      "address2": "address20"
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

