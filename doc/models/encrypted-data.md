
# Encrypted Data

Represents a container for encrypted data used in secure data transfer operations.
Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.
Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport.

## Structure

`EncryptedData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Version` | `string` | Optional | The version of the encryption algorithm used to encrypt the data (e.g., "v1", "v2"). |
| `EphemeralPublicKey` | `string` | Optional | The ephemeral public key used in the encryption process, typically for key exchange or session establishment. |
| `PublicKeyHash` | `string` | Optional | The hash of the public key used to verify the integrity and authenticity of the encryption key. |
| `Data` | `string` | Optional | The encrypted data payload, typically base64-encoded, containing the sensitive information. |

## Example (as JSON)

```json
{
  "version": "version6",
  "ephemeralPublicKey": "ephemeralPublicKey2",
  "publicKeyHash": "publicKeyHash8",
  "data": "data0"
}
```

