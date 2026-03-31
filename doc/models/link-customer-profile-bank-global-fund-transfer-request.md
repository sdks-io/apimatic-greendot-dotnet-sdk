
# Link Customer Profile Bank Global Fund Transfer Request

Link Customer Profile Bank Global Fund Transfer Request – Represents the data required to link a bank account to a customer profile for global fund transfer operations.
Used to submit encrypted bank account information for secure linking, supporting idempotency and partner-specific logic.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`LinkCustomerProfileBankGlobalFundTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Salt` | `string` | Required | Unique identifier (UUID) used by the encryption endpoint. Should match the RequestId provided in the header.<br>Used for idempotency and encryption. |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Required | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "salt": "00000000-0000-0000-0000-000000000000",
  "encryptedData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  }
}
```

