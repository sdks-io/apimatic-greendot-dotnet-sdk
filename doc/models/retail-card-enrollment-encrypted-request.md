
# Retail Card Enrollment Encrypted Request

Represents a request to enroll a retail card using encrypted user data.
Inherits all properties from Gd.Bos.DataTransfer.Request.RetailCardEnrollmentRequest.

## Structure

`RetailCardEnrollmentEncryptedRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `RetailCardIdentifier` | `string` | Optional | The unique identifier for the retail card being enrolled. |
| `Account` | [`RetailAccount`](../../doc/models/retail-account.md) | Optional | Represents account details for retail card enrollment, including product code, currency, terms acceptances, and fraud data.<br>Used to provide account-level information during onboarding or account creation for retail card products. |
| `ContactVerificationIdentifiers` | `List<string>` | Optional | A list of identifiers (such as email or phone) used to verify the contact information for the enrollment. |
| `RequestTempCardOnly` | `bool?` | Optional | Indicates whether the enrollment request is for a temporary card only. |

## Example (as JSON)

```json
{
  "userData": {
    "version": "version4",
    "ephemeralPublicKey": "ephemeralPublicKey4",
    "publicKeyHash": "publicKeyHash0",
    "data": "data8"
  },
  "retailCardIdentifier": "retailCardIdentifier0",
  "account": {
    "productCode": "productCode2",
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
  "contactVerificationIdentifiers": [
    "contactVerificationIdentifiers5",
    "contactVerificationIdentifiers6",
    "contactVerificationIdentifiers7"
  ],
  "requestTempCardOnly": false
}
```

