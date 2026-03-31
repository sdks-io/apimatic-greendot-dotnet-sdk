
# Create Owner Encrypted Request

Represents a request to create a new owner using encrypted owner data.
Inherits all properties from Gd.Bos.DataTransfer.Request.CreateOwnerRequest.

## Structure

`CreateOwnerEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedOwnerData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ConfirmedIndividual` | `bool?` | Optional | Indicates whether the individual has been confirmed (e.g., for KYC or compliance). |

## Example (as JSON)

```json
{
  "encryptedOwnerData": {
    "version": "version2",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash2",
    "data": "data6"
  },
  "confirmedIndividual": false
}
```

