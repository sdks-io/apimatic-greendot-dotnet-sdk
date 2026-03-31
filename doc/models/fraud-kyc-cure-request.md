
# Fraud Kyc Cure Request

Represents a request to perform KYC (Know Your Customer) and fraud cure operations for a user on an account.
Contains encrypted user data, fraud metadata, and contact verification information.

## Structure

`FraudKycCureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the account for which KYC/fraud cure is being performed. |
| `UserIdentifier` | `string` | Optional | The unique identifier (UID or GUID) of the user for whom KYC/fraud cure is being performed. |
| `EncryptedUserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `FraudData` | `object` | Optional | Optional. Additional fraud-related data as key-value pairs for further analysis or processing. |
| `ContactVerificationIdentifiers` | `List<string>` | Optional | Optional. A list of contact verification identifiers (e.g., email, phone) used for verifying user contact information. |
| `ProspectType` | `string` | Optional | Optional. The type of prospect (e.g., "new", "existing") for the KYC process. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier0",
  "userIdentifier": "userIdentifier8",
  "encryptedUserData": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  },
  "fraudData": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "contactVerificationIdentifiers": [
    "contactVerificationIdentifiers5",
    "contactVerificationIdentifiers4",
    "contactVerificationIdentifiers3"
  ]
}
```

