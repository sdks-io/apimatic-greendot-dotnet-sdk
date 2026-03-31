
# Encrypted Add Account Holder Request

Represents a request to add an account holder to an existing account using encrypted user profile data.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`EncryptedAddAccountHolderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductMaterialType` | `string` | Optional | The product material type for the account holder (e.g., "plastic", "virtual"). |
| `RequestPhysicalCard` | `bool?` | Optional | Indicates whether a physical card should be requested for the new account holder.<br>Defaults to true.<br><br>**Default**: `true` |
| `Currency` | `string` | Optional | The currency code (e.g., "USD") for the account holder's account. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the account holder.<br>Each item represents a specific terms acceptance record. |
| `UserProfile` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |

## Example (as JSON)

```json
{
  "requestPhysicalCard": true,
  "productMaterialType": "productMaterialType8",
  "currency": "currency4",
  "termsAcceptances": [
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    },
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    }
  ],
  "userProfile": {
    "version": "version2",
    "ephemeralPublicKey": "ephemeralPublicKey6",
    "publicKeyHash": "publicKeyHash2",
    "data": "data6"
  }
}
```

