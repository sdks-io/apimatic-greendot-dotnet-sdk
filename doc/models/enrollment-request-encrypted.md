
# Enrollment Request Encrypted

Represents a request to enroll a new account or user using encrypted user and PIN data.
Inherits all properties from Gd.Bos.DataTransfer.Request.EnrollmentRequest.

## Structure

`EnrollmentRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `User` | [`EncryptedUser`](../../doc/models/encrypted-user.md) | Optional | Container for encrypted user information, including the encrypted user data payload<br>and a list of terms and conditions acceptances.<br>Used for secure transmission and processing of sensitive user data. |
| `EncryptedFraudData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `ContactVerificationIdentifiers` | `List<string>` | Optional | A list of identifiers (such as email or phone) used to verify the contact information for the enrollment. |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Represents a Green Dot account, including identifiers, product and status information, account holders, purses, eligibility, and related metadata.<br>This class is used to provide a comprehensive view of an account's state, configuration, and associated entities for account management, transfer, and reporting operations. |
| `RequestPhysicalCardFlag` | `bool?` | Optional | Indicates whether a physical card should be requested during enrollment. |
| `ExecuteKycFlag` | `bool?` | Optional | Indicates whether KYC (Know Your Customer) checks should be executed as part of the enrollment. |
| `UpgradeFlag` | `bool?` | Optional | Indicates whether the account should be upgraded (e.g., to a higher product tier) during enrollment. |
| `InstantIssue` | [`InstantIssue`](../../doc/models/instant-issue.md) | Optional | Represents instant card issuance details for an account, including the mapping identifier and type.<br>Used to specify instant issue configuration during account enrollment or card issuance. |

## Example (as JSON)

```json
{
  "user": {
    "encryptedUserData": {
      "version": "version6",
      "ephemeralPublicKey": "ephemeralPublicKey2",
      "publicKeyHash": "publicKeyHash8",
      "data": "data0"
    }
  },
  "encryptedFraudData": {
    "version": "version8",
    "ephemeralPublicKey": "ephemeralPublicKey0",
    "publicKeyHash": "publicKeyHash6",
    "data": "data2"
  },
  "contactVerificationIdentifiers": [
    "contactVerificationIdentifiers1"
  ],
  "account": {
    "accountIdentifier": "accountIdentifier2",
    "accountReferenceNumber": "accountReferenceNumber2",
    "productCode": "productCode2",
    "productTierKey": 122,
    "cipLevel": "cipLevel8"
  },
  "requestPhysicalCardFlag": false
}
```

