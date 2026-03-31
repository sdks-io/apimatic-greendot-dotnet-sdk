
# Mrdc Partial Transfer Response Error Exception

Represents the response returned after processing a partial Mobile Remote Deposit Capture (MRDC) transfer request.
Contains details about the created partial MRDC transfer, including transfer identifiers, check status, posting information, and any associated fraud data.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`MrdcPartialTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`MrdcPartialMainTransfer`](../../doc/models/mrdc-partial-main-transfer.md) | Optional | Represents the main transfer record for a partial MRDC (Mobile Remote Deposit Capture) transaction.<br>Contains account and transfer identifiers, check amount, status, key event dates, rejection reason, and posting information.<br>Used to track and communicate the state and details of a check deposit transaction, supporting reconciliation, posting workflows, compliance, and audit trails. |
| `FraudData` | `object` | Optional | Optional. A dictionary of key/value pairs containing fraud detection data associated with the transfer. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "accountIdentifier": "accountIdentifier0",
    "transferIdentifier": "transferIdentifier4",
    "checkAmount": 135.6,
    "transferStatus": "transferStatus4",
    "checkReturnedDate": "checkReturnedDate4"
  },
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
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

