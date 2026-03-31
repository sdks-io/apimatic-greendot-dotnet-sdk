
# Create Disbursement Cash Request

Create Disbursement Cash Request – Represents the data required to create a cash disbursement link.
Used to securely transmit encrypted cash disbursement information for linking to an account.

## Structure

`CreateDisbursementCashRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedCash` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedCash": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  }
}
```

