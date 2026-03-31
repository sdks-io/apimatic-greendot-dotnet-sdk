
# Create Payee Response Error Exception

Create Payee Response – Contains the result of a payee creation operation.
Returns the unique identifier assigned to the new payee and the resulting payee status.
Used to confirm successful payee creation and provide the payee identifier for subsequent operations.

*This model accepts additional fields of type object.*

## Structure

`CreatePayeeResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeIdentifier` | `string` | Optional | The unique identifier assigned to the newly created payee.<br>Use this identifier for future operations involving this payee. |
| `PayeeStatus` | [`PayeeStatus?`](../../doc/models/payee-status.md) | Optional | The status of the payee after creation.<br>Possible values are defined in Gd.Bos.DataTransfer.Response.CreatePayeeResponse.PayeeStatus (e.g., Active, Inactive). |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payeeIdentifier": "payeeIdentifier2",
  "payeeStatus": "active",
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

