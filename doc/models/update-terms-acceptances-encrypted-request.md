
# Update Terms Acceptances Encrypted Request

Represents a request to update terms acceptances using encrypted email data.
Inherits all properties from Gd.Bos.DataTransfer.Request.UpdateTermsAcceptancesRequest.

## Structure

`UpdateTermsAcceptancesEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedEmail` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms acceptances to be updated for the account.<br>Each item represents a specific terms and conditions acceptance record. |
| `PartnerAccountIdentifier` | `string` | Optional | Optional. The partner's account identifier, if applicable.<br>Used for cross-referencing with partner systems. |

## Example (as JSON)

```json
{
  "encryptedEmail": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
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
    },
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    }
  ],
  "partnerAccountIdentifier": "partnerAccountIdentifier6"
}
```

