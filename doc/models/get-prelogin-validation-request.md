
# Get Prelogin Validation Request

Represents a request to perform pre-login validation using encrypted data.

## Structure

`GetPreloginValidationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedPrivatePreloginValidationData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedPrivatePreloginValidationData": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash4",
    "data": "data2"
  }
}
```

