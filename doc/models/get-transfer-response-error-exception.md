
# Get Transfer Response Error Exception

Represents the response returned when retrieving details of a Green Dot Funds Transfer (GFT) operation.
Contains comprehensive information about the transfer, including status, amounts, processor/network details, and any associated network response codes.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

*This model accepts additional fields of type object.*

## Structure

`GetTransferResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Transfer` | [`GftTransfer`](../../doc/models/gft-transfer.md) | Optional | Represents the details of a Green Dot Funds Transfer (GFT) operation.<br>Contains comprehensive information about the transfer, including identifiers, status, transaction and fee amounts, processor and network details, and a breakdown of applied fees.<br>Used in transfer-related responses to provide a complete view of the transfer's outcome, financials, and processing context. |
| `TransferNetworkResponse` | [`TransferNetworkResponse`](../../doc/models/transfer-network-response.md) | Optional | Represents the network response details for a Green Dot Funds Transfer (GFT) operation.<br>Contains information about the payment processor and network status, including processor code, network status code, and a human-readable status description.<br>Used to provide additional context about the outcome of a transfer as reported by external payment networks or processors. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transfer": {
    "transferId": "transferId6",
    "transferStatus": "transferStatus4",
    "transferStatusReason": "transferStatusReason8",
    "externalReferenceId": "externalReferenceId6",
    "transactionDate": "2016-03-13T12:52:32.123Z"
  },
  "transferNetworkResponse": {
    "processorCode": "processorCode6",
    "networkStatusCode": "networkStatusCode4",
    "networkStatusDescription": "networkStatusDescription2"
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

