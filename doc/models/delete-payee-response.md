
# Delete Payee Response

Delete Payee Response – Contains the result of a payee deletion operation.
Used to confirm the outcome of deleting a payee from an account, including the resulting payee status.
Inherits standard response header and response details from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`DeletePayeeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PayeeStatus` | `string` | Optional | The status of the payee after deletion.<br>Typical values are "inactive" or "deleted" to indicate the payee is no longer available for bill payments. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "payeeStatus": "payeeStatus6",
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
    }
  ]
}
```

