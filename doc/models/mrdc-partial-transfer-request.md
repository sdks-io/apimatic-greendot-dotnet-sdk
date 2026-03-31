
# Mrdc Partial Transfer Request

Represents a request to initiate a partial Mobile Remote Deposit Capture (MRDC) transfer.
Used to submit a check deposit for a partial amount, including check image data, deposit amount, currency, and routing details.
Contains all necessary information for processing a partial MRDC transaction, such as the transfer identifier, currency, and endpoints for both the check source and target account.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`MrdcPartialTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransferIdentifier` | `string` | Optional | The unique identifier for the MRDC transfer. Used for tracking, idempotency, and reference. |
| `Currency` | `string` | Optional | The ISO 4217 currency code for the deposit (e.g., "USD"). |
| `TransferRoute` | [`MrdcPartialTransferRoute`](../../doc/models/mrdc-partial-transfer-route.md) | Optional | Represents the routing details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.<br>Contains the transaction amount, source endpoint (including check image and device data), and target endpoint (such as the destination account).<br>Used to initiate and process partial check deposit transactions, supporting workflows that require check image capture, device metadata, and posting information for risk assessment and compliance. |

## Example (as JSON)

```json
{
  "transferIdentifier": "transferIdentifier4",
  "currency": "currency8",
  "transferRoute": {
    "transactionAmount": 110.68,
    "sourceTransferEndpoint": {
      "latitude": 205.42,
      "longitude": 48.38,
      "encryptedCheckImageData": {
        "version": "version0",
        "ephemeralPublicKey": "ephemeralPublicKey8",
        "publicKeyHash": "publicKeyHash4",
        "data": "data4"
      },
      "encryptedCheckX9Data": {
        "version": "version4",
        "ephemeralPublicKey": "ephemeralPublicKey4",
        "publicKeyHash": "publicKeyHash0",
        "data": "data8"
      },
      "imageFormat": "imageFormat8"
    },
    "targetTransferEndpoint": {
      "accountIdentifier": "accountIdentifier2"
    }
  }
}
```

