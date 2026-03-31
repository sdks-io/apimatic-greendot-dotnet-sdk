
# Add External Card Encrypted Request

Represents a request to add an external card using encrypted card data.

## Structure

`AddExternalCardEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedExternalCardData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account to which the external card will be added. |
| `FirstName` | `string` | Optional | The first name of the cardholder. |
| `LastName` | `string` | Optional | The last name of the cardholder. |
| `NickName` | `string` | Optional | The nickname for the external card. |
| `Action` | `string` | Optional | The action to perform (e.g., "add", "update", "remove"). |
| `Address1` | `string` | Optional | The first line of the cardholder's address. |
| `Address2` | `string` | Optional | The second line of the cardholder's address (optional). |
| `City` | `string` | Optional | The city of the cardholder's address. |
| `State` | `string` | Optional | The state or province of the cardholder's address. |
| `Zip` | `string` | Optional | The ZIP or postal code of the cardholder's address. |

## Example (as JSON)

```json
{
  "encryptedExternalCardData": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash2",
    "data": "data0"
  },
  "accountIdentifier": "accountIdentifier6",
  "firstName": "firstName0",
  "lastName": "lastName8",
  "nickName": "nickName0"
}
```

