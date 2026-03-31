
# Create Disbursement Ach Request

Create Disbursement ACH Request – Represents the data required to create an ACH disbursement link.
Used to securely transmit encrypted ACH information for linking to an account.

## Structure

`CreateDisbursementAchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedAch` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedAch": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash6",
    "data": "data2"
  }
}
```

