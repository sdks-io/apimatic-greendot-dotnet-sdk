
# Create Guest Verification Encrypted Request

Represents a guest verification (payee) creation request with encrypted user data.

## Structure

`CreateGuestVerificationEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `User` | [`EncryptedUser`](../../doc/models/encrypted-user.md) | Optional | Container for encrypted user information, including the encrypted user data payload<br>and a list of terms and conditions acceptances.<br>Used for secure transmission and processing of sensitive user data. |
| `TransferIdentifier` | `string` | Optional | Gets or sets the unique identifier for the transfer associated with the guest verification. |
| `Device` | [`DeviceInfo`](../../doc/models/device-info.md) | Optional | Represents device-specific information used when initiating a transfer or other sensitive operation.<br>Contains details about the device and network, such as device ID, make, model, operating system, and IP addresses.<br>Used for device identification, risk assessment, auditing, and fraud prevention. |

## Example (as JSON)

```json
{
  "user": {
    "encryptedUserData": {
      "version": "version6",
      "ephemeralPublicKey": "ephemeralPublicKey2",
      "publicKeyHash": "publicKeyHash8",
      "data": "data0"
    }
  },
  "transferIdentifier": "transferIdentifier6",
  "device": {
    "deviceId": "deviceId6",
    "deviceMake": "deviceMake0",
    "deviceVersion": "deviceVersion4",
    "deviceOS": "deviceOS8",
    "deviceOSVersion": "deviceOSVersion2"
  }
}
```

