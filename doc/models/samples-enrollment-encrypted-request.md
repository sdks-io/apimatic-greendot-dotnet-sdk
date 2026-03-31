
# Samples Enrollment Encrypted Request

Represents a request to enroll a new account or user using encrypted user data.
Inherits all properties from Gd.Bos.DataTransfer.Request.SamplesEnrollmentRequest.

## Structure

`SamplesEnrollmentEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ProspectIdentifier` | `string` | Optional | The unique identifier for the prospect being enrolled. |
| `Account` | [`SamplesAccount`](../../doc/models/samples-account.md) | Optional | Represents account details for the Samples enrollment process, including currency, terms acceptances, and fraud data.<br>Used to provide account-level information during onboarding or account creation. |
| `UpgradeToEmv` | `bool?` | Optional | Indicates whether the account should be upgraded to EMV (chip card) during enrollment. |
| `ContactVerificationIdentifier` | `string` | Optional | The identifier (such as email or phone) used to verify the contact information for the enrollment. |

## Example (as JSON)

```json
{
  "userData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "prospectIdentifier": "prospectIdentifier8",
  "account": {
    "currency": "currency0",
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
    "fraudData": {
      "key0": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "upgradeToEMV": false,
  "contactVerificationIdentifier": "contactVerificationIdentifier0"
}
```

