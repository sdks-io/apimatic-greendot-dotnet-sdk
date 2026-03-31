
# Mrdc Partial Source Endpoint

Represents the source endpoint details for a partial MRDC (Mobile Remote Deposit Capture) transfer operation.
Contains geolocation, encrypted check image data, device information, and posting details for the transaction.
Used to capture and transfer all relevant source-side data for a check deposit, supporting risk assessment, compliance, and posting workflows.

## Structure

`MrdcPartialSourceEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `double?` | Optional | The latitude coordinate where the check image was captured. |
| `Longitude` | `double?` | Optional | The longitude coordinate where the check image was captured. |
| `EncryptedCheckImageData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `EncryptedCheckX9Data` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ImageFormat` | `string` | Optional | The format of the check images (e.g., "JPEG", "PNG"). |
| `Device` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |
| `PostingInfos` | [`List<PostingInfo>`](../../doc/models/posting-info.md) | Optional | A list of posting information records for the transaction, such as posting tokens, amounts, and deposit dates. |

## Example (as JSON)

```json
{
  "latitude": 0.82,
  "longitude": 252.98,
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
}
```

