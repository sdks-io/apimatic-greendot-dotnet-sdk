
# Get Transfer Status Response Error Exception

Get Transfer Status Response – Contains the status and details of a specific transfer.
Used to provide transaction details for a given transfer identifier.

*This model accepts additional fields of type object.*

## Structure

`GetTransferStatusResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transaction` | [`DisbursementTransactionDetail`](../../doc/models/disbursement-transaction-detail.md) | Optional | Disbursement Transaction Detail – Represents detailed information about a disbursement transaction.<br>Used to provide transaction attributes such as identifiers, status, claim code, original transaction codes, source and destination entities, and additional options in transfer status and history responses.<br>Inherits common transaction properties from Gd.Bos.DataTransfer.Response.ResponseObjects.DisbursementTransferInfo. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": {
    "transferIdentifier": "transferIdentifier4",
    "status": "status0",
    "statusReason": "statusReason8",
    "claimCode": "claimCode4",
    "claimCodeExpirationDate": "claimCodeExpirationDate6"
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

