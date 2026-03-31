
# Create Disbursement Bank Card Request

Create Disbursement Bank Card Request – Represents the data required to create a bank card disbursement link.
Used to securely transmit encrypted bank card information for linking to an account.

## Structure

`CreateDisbursementBankCardRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedBankCard` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedBankCard": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  }
}
```

