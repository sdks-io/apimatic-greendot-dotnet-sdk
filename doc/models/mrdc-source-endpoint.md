
# Mrdc Source Endpoint

Represents the source endpoint details for a Mobile Remote Deposit Capture (MRDC) transfer.
Contains information about the location, check image, image format, and device used to submit the check deposit.

## Structure

`MrdcSourceEndpoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `double?` | Optional | The latitude coordinate where the check deposit was initiated.<br>Used for geolocation and fraud prevention purposes. |
| `Longitude` | `double?` | Optional | The longitude coordinate where the check deposit was initiated.<br>Used for geolocation and fraud prevention purposes. |
| `EncryptedCheckImageData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ImageFormat` | `string` | Optional | The format of the check image (e.g., "jpg", "png").<br>Indicates the file type of the submitted check image. |
| `Device` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |

## Example (as JSON)

```json
{
  "latitude": 6.36,
  "longitude": 4.16,
  "encryptedCheckImageData": {
    "version": "version0",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash4",
    "data": "data4"
  },
  "imageFormat": "imageFormat6",
  "device": {
    "deviceId": "deviceId6",
    "deviceMake": "deviceMake0",
    "deviceVersion": "deviceVersion4",
    "deviceOS": "deviceOS8",
    "deviceOSVersion": "deviceOSVersion2"
  }
}
```

