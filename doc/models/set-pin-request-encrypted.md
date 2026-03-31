
# Set Pin Request Encrypted

Represents a request to set or reset the ATM PIN for a payment instrument using an encrypted PIN value.

## Structure

`SetPinRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedPin` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Channel` | [`Channel?`](../../doc/models/channel.md) | Optional | The channel through which the PIN set request is initiated (e.g., IVR, Mobile, Web). |

## Example (as JSON)

```json
{
  "encryptedPin": {
    "version": "version2",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash2",
    "data": "data6"
  },
  "channel": "Mobile"
}
```

