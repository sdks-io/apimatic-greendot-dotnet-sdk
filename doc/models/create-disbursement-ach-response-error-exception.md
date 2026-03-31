
# Create Disbursement Ach Response Error Exception

Create Disbursement ACH Response – Contains the result of an ACH link creation operation.
Used to confirm the creation and provide details of the linked ACH disbursement.

*This model accepts additional fields of type object.*

## Structure

`CreateDisbursementAchResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ach` | [`DisbursementLink`](../../doc/models/disbursement-link.md) | Optional | Disbursement Link – Represents a link or reference to a disbursement resource, such as a bank card, cash, or ACH disbursement.<br>Used to provide details about the disbursement link, including its identifier, URI, status, funds availability, and card association type. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ach": {
    "linkId": "linkId2",
    "uri": "uri0",
    "status": "status8",
    "fundsAvailability": "fundsAvailability0",
    "cardAssociationType": "cardAssociationType0"
  },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

