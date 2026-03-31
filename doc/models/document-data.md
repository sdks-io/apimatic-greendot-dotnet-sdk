
# Document Data

Represents the extracted document data returned after a scan capture or identity verification operation.
Contains encrypted identity data, onboarding ID, document type, and template type.
Used to securely transmit identity information and document metadata for onboarding and compliance processes.

## Structure

`DocumentData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedIdentityData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `OnboardingId` | `string` | Optional | The unique onboarding identifier associated with the document and user.<br>Used to track the onboarding process and link document verification to the user account. |
| `DocumentType` | `string` | Optional | The type of document scanned (e.g., "Matricula", "Passport", "DriverLicense").<br>Used to identify the document category for verification and compliance. |
| `TemplateType` | `string` | Optional | The template type used for document recognition and extraction.<br>Used to specify the document recognition model or template applied during processing. |

## Example (as JSON)

```json
{
  "encryptedIdentityData": {
    "version": "version0",
    "ephemeralPublicKey": "ephemeralPublicKey8",
    "publicKeyHash": "publicKeyHash4",
    "data": "data4"
  },
  "onboardingID": "onboardingID6",
  "documentType": "documentType2",
  "templateType": "templateType8"
}
```

