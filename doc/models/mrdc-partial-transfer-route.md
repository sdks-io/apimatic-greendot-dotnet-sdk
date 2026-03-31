
# Mrdc Partial Transfer Route

Represents the routing details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.
Contains the transaction amount, source endpoint (including check image and device data), and target endpoint (such as the destination account).
Used to initiate and process partial check deposit transactions, supporting workflows that require check image capture, device metadata, and posting information for risk assessment and compliance.

## Structure

`MrdcPartialTransferRoute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAmount` | `double` | Required | The amount to be transferred in the MRDC transaction. |
| `SourceTransferEndpoint` | [`MrdcPartialSourceEndpoint`](../../doc/models/mrdc-partial-source-endpoint.md) | Optional | Represents the source endpoint details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.<br>Contains geolocation, encrypted check image data, device information, and posting details for the transaction.<br>Used to capture and transfer all relevant source-side data for a check deposit, supporting risk assessment, compliance, and posting workflows. |
| `TargetTransferEndpoint` | [`MrdcPartialTargetEndpoint`](../../doc/models/mrdc-partial-target-endpoint.md) | Optional | Represents the target endpoint details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.<br>Contains the destination account identifier for the check deposit transaction.<br>Used to specify where the funds from a check deposit should be credited, supporting posting and reconciliation workflows. |

## Example (as JSON)

```json
{
  "transactionAmount": 187.2,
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
```

