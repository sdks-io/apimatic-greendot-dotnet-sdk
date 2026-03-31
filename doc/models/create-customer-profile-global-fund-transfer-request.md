
# Create Customer Profile Global Fund Transfer Request

Create Customer Profile Global Fund Transfer Request – Represents the data required to create a new customer profile for global fund transfer operations.
Used to submit encrypted customer information for profile creation, supporting idempotency, partner-specific tokens, and secure data handling.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`CreateCustomerProfileGlobalFundTransferRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Salt` | `string` | Optional | Unique id in GUID format, must match the RequestID in the headers.<br>Used for idempotency and encryption. |
| `CustomerToken` | `string` | Optional | Unique Id for an existing customer profile. Use an empty string to create a new customer profile.<br>Used for idempotency and partner-specific logic. |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "salt": "eb6c967d-765a-4b18-9a6e-d4eb4df69efa",
  "customerToken": "eb6c967d-765a-4b18-9a6e-d4eb4df69efa",
  "encryptedData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  }
}
```

