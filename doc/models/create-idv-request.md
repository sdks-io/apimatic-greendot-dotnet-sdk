
# Create Idv Request

Represents a request to submit identification verification information for a user.
Used for IDV validation and account upgrade flows.

## Structure

`CreateIdvRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IdvRequestType` | `string` | Optional | The type of IDV request (e.g., "AccountUpgrade"). |
| `EncryptedIdentityDocumentation` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `FraudData` | `object` | Optional | Optional fraud data for additional verification. |

## Example (as JSON)

```json
{
  "idvRequestType": "idvRequestType2",
  "encryptedIdentityDocumentation": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash2",
    "data": "data0"
  },
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

