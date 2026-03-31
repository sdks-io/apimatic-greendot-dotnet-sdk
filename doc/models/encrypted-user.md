
# Encrypted User

Container for encrypted user information, including the encrypted user data payload
and a list of terms and conditions acceptances.
Used for secure transmission and processing of sensitive user data.

## Structure

`EncryptedUser`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedUserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedUserData": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  }
}
```

