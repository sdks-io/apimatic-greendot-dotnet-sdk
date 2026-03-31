
# Business Info Request Encrypted

Represents a request to perform a business information operation using encrypted business information data.
Inherits all properties from Gd.Bos.DataTransfer.Request.BusinessInfoRequest.

## Structure

`BusinessInfoRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedBusinessInfo` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedBusinessInfo": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  }
}
```

