
# Mrdc Transfer Route

Represents the routing details for a Mobile Remote Deposit Capture (MRDC) transfer.
Contains information about the check deposit amount, the source (including check image and device/location data),
and the target account where the funds will be deposited.

## Structure

`MrdcTransferRoute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionAmount` | `double?` | Optional | The amount of the check to be deposited, in the currency specified by the parent request (e.g., "USD"). |
| `SourceTransferEndpoint` | [`MrdcSourceEndpoint`](../../doc/models/mrdc-source-endpoint.md) | Optional | Represents the source endpoint details for a Mobile Remote Deposit Capture (MRDC) transfer.<br>Contains information about the location, check image, image format, and device used to submit the check deposit. |
| `TargetTransferEndpoint` | [`MrdcTargetEndpoint`](../../doc/models/mrdc-target-endpoint.md) | Optional | Represents the target endpoint for a Mobile Remote Deposit Capture (MRDC) transfer.<br>Specifies the account where the check funds will be deposited after a successful MRDC transaction. |

## Example (as JSON)

```json
{
  "transactionAmount": 107.96,
  "sourceTransferEndpoint": {
    "latitude": 205.42,
    "longitude": 48.38,
    "encryptedCheckImageData": {
      "version": "version0",
      "ephemeralPublicKey": "ephemeralPublicKey8",
      "publicKeyHash": "publicKeyHash4",
      "data": "data4"
    },
    "imageFormat": "imageFormat8",
    "device": {
      "deviceId": "deviceId6",
      "deviceMake": "deviceMake0",
      "deviceVersion": "deviceVersion4",
      "deviceOS": "deviceOS8",
      "deviceOSVersion": "deviceOSVersion2"
    }
  },
  "targetTransferEndpoint": {
    "accountIdentifier": "accountIdentifier2"
  }
}
```

