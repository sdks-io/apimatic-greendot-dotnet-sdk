
# Create Kyc 2 Request

Represents a request to create a KYC2 gate for a user.
Used to submit SSN for KYC2 verification, supporting both plain and encrypted SSN for secure transmission.
Includes a user identifier for internal correlation and tracking.

## Structure

`CreateKyc2Request`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ssn` | `string` | Optional | The full SSN of the user.<br>Used for identity verification in KYC2 flows. |
| `EncryptedSsn` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "ssn": "ssn0",
  "encryptedSsn": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  }
}
```

