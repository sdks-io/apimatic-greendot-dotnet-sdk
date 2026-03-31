
# User

Represents user profile information associated with an account holder.
Contains personal details, identity information, account status, and KYC (Know Your Customer) state data.
Used to provide a comprehensive view of the user's identity, preferences, and compliance status within the system.

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | The user's first name. |
| `LastName` | `string` | Optional | The user's last name. |
| `DobStatus` | `string` | Optional | The status of the user's date of birth verification. |
| `Last4Identity` | `string` | Optional | The last four digits of the user's identity number. |
| `IdentityType` | `string` | Optional | The type of identity document or number provided (e.g., "SSN", "Passport", "DriverLicense"). |
| `UserIdentifier` | `string` | Optional | The unique identifier assigned to the user within the system. |
| `PeerTransferAcceptPreference` | `string` | Optional | The user's preference for accepting peer-to-peer transfers (e.g., "AutoAccept", "ManualAccept"). |
| `Status` | `string` | Optional | The current status of the user (e.g., "Active", "Inactive", "Suspended"). |
| `IsPrimaryAccountHolder` | `bool?` | Optional | Indicates whether the user is the primary account holder. |
| `KycStateData` | [`KycStateData`](../../doc/models/kyc-state-data.md) | Optional | Represents the Know Your Customer (KYC) state data for a user.<br>Contains information about OFAC (Office of Foreign Assets Control) screening status, overall KYC status, and any pending KYC gates.<br>Used to track regulatory compliance and the current state of user verification during onboarding or account management. |

## Example (as JSON)

```json
{
  "firstName": "firstName8",
  "lastName": "lastName0",
  "dobStatus": "dobStatus8",
  "last4Identity": "last4Identity6",
  "identityType": "identityType2"
}
```

