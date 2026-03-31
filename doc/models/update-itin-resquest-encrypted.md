
# Update Itin Resquest Encrypted

Represents a request to update an ITIN using encrypted identification number data.
Inherits all properties from Gd.Bos.DataTransfer.Request.UpdateItinResquest.

## Structure

`UpdateItinResquestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedIdNumber` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the account for which the ITIN is being updated. |
| `UserIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the user whose ITIN is being updated. |

## Example (as JSON)

```json
{
  "encryptedIdNumber": {
    "version": "version0",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash4",
    "data": "data4"
  },
  "accountIdentifier": "accountIdentifier6",
  "userIdentifier": "userIdentifier2"
}
```

