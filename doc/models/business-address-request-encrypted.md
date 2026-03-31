
# Business Address Request Encrypted

Represents a request to perform a business address operation using encrypted address data.
Inherits all properties from Gd.Bos.DataTransfer.Request.Business.BusinessAddressRequest.

## Structure

`BusinessAddressRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedBusinessAddress` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "encryptedBusinessAddress": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash6",
    "data": "data2"
  }
}
```

