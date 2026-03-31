
# Update Customer Profile Global Fund Transfer Request Encrypted

Update Customer Profile Global Fund Transfer Request (Encrypted) – Used for secure scenarios where customer data is provided encrypted.
Contains the encrypted customer profile data.

## Structure

`UpdateCustomerProfileGlobalFundTransferRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `Salt` | `string` | Optional | Unique id in GUID format, must match the RequestID in the headers.<br>Used for idempotency and encryption. |

## Example (as JSON)

```json
{
  "encryptedData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "salt": "salt8"
}
```

