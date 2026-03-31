
# Link Customer Profile Global Fund Transfer Response Error Exception

Represents the response returned after linking a card to a customer profile for global fund transfer operations.
Contains the customer profile reference and the status of the card link.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`LinkCustomerProfileGlobalFundTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Link` | [`GlobalFundTransferLink`](../../doc/models/global-fund-transfer-link.md) | Optional | Global Fund Transfer Link – Represents the status and details of the link between a card and an external account for global fund transfer operations.<br>Used to convey the link identifier, funds availability, and current status of the linked card. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "link": {
    "linkId": "00000000-0000-0000-0000-000000000000",
    "fundsAvailability": "fundsAvailability4",
    "status": "status8"
  },
  "responseDetails": [
    {
      "code": 0,
      "subCode": 0,
      "description": "Success",
      "url": "http://tbd"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

