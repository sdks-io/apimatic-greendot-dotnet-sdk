
# Update User Request

Represents a request to update an existing user profile in the system.
Contains fields for updating user identifiers, preferences, terms acceptances, contact verification, and other user metadata.
Used in the Update User API to modify user information, preferences, and compliance-related attributes.
Inherits standard request metadata from Gd.Bos.DataTransfer.Request.RequestBase.

## Structure

`UpdateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PeerTransferAcceptPreference` | `string` | Optional | The user's preference for accepting peer-to-peer transfers (e.g., "AutoAccept", "ManualAccept"). |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | A list of terms and conditions acceptances, indicating which terms the user has agreed to and the acceptance date/time. |
| `ContactVerificationIdentifiers` | `List<Guid>` | Optional | A list of contact verification identifiers (GUIDs) used to verify user contact methods (e.g., email, phone). |
| `UserIdCreateDate` | `string` | Optional | The date and time when the user identifier was created, typically in ISO 8601 format. |
| `PasswordChangeDate` | `string` | Optional | The date and time when the user's password was last changed, typically in ISO 8601 format. |
| `Ignoremfa` | `string` | Optional | Indicates whether multi-factor authentication (MFA) should be ignored for this request. Used for specific scenarios. |

## Example (as JSON)

```json
{
  "peerTransferAcceptPreference": "peerTransferAcceptPreference2",
  "termsAcceptances": [
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    }
  ],
  "contactVerificationIdentifiers": [
    "0000067f-0000-0000-0000-000000000000",
    "0000067e-0000-0000-0000-000000000000",
    "0000067d-0000-0000-0000-000000000000"
  ],
  "userIdCreateDate": "userIdCreateDate6",
  "passwordChangeDate": "passwordChangeDate6"
}
```

