
# User Profile

Represents a user profile with identity, contact, and consent information.

## Structure

`UserProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountIdentifier` | `string` | Optional | The unique identifier for the account associated with this user profile. |
| `UserIdentifier` | `string` | Optional | The unique identifier for the user. |
| `PeerTransferAcceptPreference` | `string` | Optional | The user's peer transfer acceptance preference (e.g., "acceptAll", "acceptNone"). |
| `ProfileData` | [`ProfileData`](../../doc/models/profile-data.md) | Optional | Represents a user's personal profile data, including name, addresses, and date of birth.<br>Used to store and transfer user identity and contact information for onboarding, profile management, and compliance purposes. |
| `Email` | [`Email`](../../doc/models/email.md) | Optional | Represents an email address and related metadata for a user.<br>Contains the email address, verification status, default flag, and last updated timestamp.<br>Used to store and manage user contact information for notifications, authentication, and communication purposes. |
| `EmailHistory` | [`List<Email>`](../../doc/models/email.md) | Optional | - |
| `PhoneNumbers` | [`List<PhoneNumber>`](../../doc/models/phone-number.md) | Optional | - |
| `PhoneNumbersHistory` | [`List<PhoneNumber>`](../../doc/models/phone-number.md) | Optional | - |
| `Identities` | [`List<Identity>`](../../doc/models/identity.md) | Optional | The list of identity documents or numbers associated with the user (e.g., SSN, passport). |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | The list of terms and conditions acceptances for the user. |

## Example (as JSON)

```json
{
  "accountIdentifier": "accountIdentifier4",
  "userIdentifier": "userIdentifier4",
  "peerTransferAcceptPreference": "peerTransferAcceptPreference0",
  "profileData": {
    "firstName": "firstName6",
    "middleName": "middleName6",
    "lastName": "lastName2",
    "addresses": [
      {
        "addressLine1": "addressLine16",
        "addressLine2": "addressLine24",
        "city": "city4",
        "state": "state0",
        "zipCode": "zipCode6"
      }
    ],
    "lastUpdatedDateTime": "lastUpdatedDateTime8"
  },
  "email": {
    "emailAddress": "emailAddress6",
    "isVerified": false,
    "isDefault": false,
    "lastUpdatedDateTime": "lastUpdatedDateTime6"
  }
}
```

