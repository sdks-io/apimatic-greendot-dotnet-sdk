
# Encrypted Linked Account Request

Represents a request to create or link a new account using encrypted user profile data.
Inherits all properties from Gd.Bos.DataTransfer.Request.LinkedAccountRequest.

## Structure

`EncryptedLinkedAccountRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserProfile` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the account to which a new account will be linked. |
| `LinkedProductCode` | `string` | Optional | The product code for the linked account (e.g., card program, account type). |
| `ProductMaterialType` | `string` | Optional | The material type for the linked product (e.g., "plastic", "virtual"). |
| `RequestPhysicalCard` | `bool?` | Optional | Indicates whether a physical card should be requested for the linked account.<br>Defaults to true.<br><br>**Default**: `true` |
| `Currency` | `string` | Optional | The currency code (e.g., "USD") for the linked account. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the linked account.<br>Each item represents a record of a user's acceptance of specific terms and conditions. |

## Example (as JSON)

```json
{
  "requestPhysicalCard": true,
  "userProfile": {
    "version": "version2",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash2",
    "data": "data6"
  },
  "accountIdentifier": "accountIdentifier2",
  "linkedProductCode": "linkedProductCode2",
  "productMaterialType": "productMaterialType4"
}
```

