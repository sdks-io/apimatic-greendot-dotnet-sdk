
# Get Purchase Status Response

Represents the response returned after retrieving the status of purchase transactions.
Contains a list of payment status details for each transaction.
Inherits standard response metadata from Gd.Bos.DataTransfer.Response.ResponseBase.

## Structure

`GetPurchaseStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentStatus` | [`List<PaymentStatusDetail>`](../../doc/models/payment-status-detail.md) | Optional | The list of payment status details for each purchase transaction.<br>Each Gd.Bos.DataTransfer.Response.PaymentStatusDetail includes transaction identifiers, amounts, approval codes, and related metadata. |
| `ResponseDetails` | [`List<ResponseDetail>`](../../doc/models/response-detail.md) | Optional | Required: A list of response details providing status codes, descriptions, and additional information about the result of the operation. |

## Example (as JSON)

```json
{
  "paymentStatus": [
    {
      "messageType": "messageType6",
      "paymentInstrumentIdentifier": "paymentInstrumentIdentifier4",
      "transactionIdentifier": "transactionIdentifier2",
      "systemTraceNumber": "systemTraceNumber2",
      "retrievalReferenceNumber": "retrievalReferenceNumber6"
    },
    {
      "messageType": "messageType6",
      "paymentInstrumentIdentifier": "paymentInstrumentIdentifier4",
      "transactionIdentifier": "transactionIdentifier2",
      "systemTraceNumber": "systemTraceNumber2",
      "retrievalReferenceNumber": "retrievalReferenceNumber6"
    },
    {
      "messageType": "messageType6",
      "paymentInstrumentIdentifier": "paymentInstrumentIdentifier4",
      "transactionIdentifier": "transactionIdentifier2",
      "systemTraceNumber": "systemTraceNumber2",
      "retrievalReferenceNumber": "retrievalReferenceNumber6"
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
  ]
}
```

