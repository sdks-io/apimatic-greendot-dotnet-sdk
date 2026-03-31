
# Create Kyc 1 Request

Represents a request to create a KYC1 gate for a user.
Used to submit SSN suffix for KYC1 verification.

## Structure

`CreateKyc1Request`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SsnSuffix` | `string` | Optional | The last four digits of the user's SSN. |
| `EncryptedSsnSuffix` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "ssnSuffix": "ssnSuffix6",
  "encryptedSsnSuffix": {
    "version": "version2",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash2",
    "data": "data6"
  }
}
```

