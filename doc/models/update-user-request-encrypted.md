
# Update User Request Encrypted

Represents an update user request with encrypted user data.
Inherits all properties from Gd.Bos.DataTransfer.Request.UpdateUserRequest and adds an encrypted user data payload.

## Structure

`UpdateUserRequestEncrypted`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncryptedUserData` | [`EncryptedData`](../../doc/models/encrypted-data.md) | Optional | Represents a container for encrypted data used in secure data transfer operations.<br>Contains the encrypted payload and associated cryptographic metadata, including encryption version, ephemeral public key, and public key hash.<br>Used to securely transmit sensitive information such as user data, ensuring confidentiality and integrity during transport. |
| `PeerTransferAcceptPreference` | `string` | Optional | The user's preference for accepting peer-to-peer transfers (e.g., "AutoAccept", "ManualAccept"). |
| `TermsAcceptances` | [`List<TermsAcceptance>`](../../doc/models/terms-acceptance.md) | Optional | A list of terms and conditions acceptances, indicating which terms the user has agreed to and the acceptance date/time. |
| `ContactVerificationIdentifiers` | `List<Guid>` | Optional | A list of contact verification identifiers (GUIDs) used to verify user contact methods (e.g., email, phone). |
| `UserIdCreateDate` | `string` | Optional | The date and time when the user identifier was created, typically in ISO 8601 format. |
| `PasswordChangeDate` | `string` | Optional | The date and time when the user's password was last changed, typically in ISO 8601 format. |
| `Ignoremfa` | `string` | Optional | Indicates whether multi-factor authentication (MFA) should be ignored for this request. Used for specific scenarios. |

## Example (as JSON)

```json
{
  "encryptedUserData": {
    "version": "version6",
    "ephemeralPublicKey": "ephemeralPublicKey2",
    "publicKeyHash": "publicKeyHash8",
    "data": "data0"
  },
  "peerTransferAcceptPreference": "peerTransferAcceptPreference2",
  "termsAcceptances": [
    {
      "termsIdentifier": "termsIdentifier0",
      "termsAcceptanceDateTime": "termsAcceptanceDateTime2",
      "termsAcceptanceFlag": false
    }
  ],
  "contactVerificationIdentifiers": [
    "000001b5-0000-0000-0000-000000000000",
    "000001b6-0000-0000-0000-000000000000",
    "000001b7-0000-0000-0000-000000000000"
  ],
  "userIdCreateDate": "userIdCreateDate6"
}
```

