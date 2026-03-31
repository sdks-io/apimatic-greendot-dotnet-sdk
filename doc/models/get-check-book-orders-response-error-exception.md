
# Get Check Book Orders Response Error Exception

Represents the response returned after retrieving checkbook orders for an account.
Contains a list of checkbook order details.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetCheckBookOrdersResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CheckBookOrders` | [`List<CheckBookOrder>`](../../doc/models/check-book-order.md) | Optional | The list of checkbook orders returned by the operation.<br>Each Gd.Bos.DataTransfer.CheckBookOrder includes confirmation token, order date, status, and check number range. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "checkBookOrders": [
    {
      "orderConfirmationToken": "orderConfirmationToken6",
      "checkBookOrderDate": "2016-03-13T12:52:32.123Z",
      "checkBookOrderStatus": "checkBookOrderStatus2",
      "firstCheckNumber": "firstCheckNumber2",
      "lastCheckNumber": "lastCheckNumber8"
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

