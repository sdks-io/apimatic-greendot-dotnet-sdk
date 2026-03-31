
# Email

Represents an email address and related metadata for a user.
Contains the email address, verification status, default flag, and last updated timestamp.
Used to store and manage user contact information for notifications, authentication, and communication purposes.

## Structure

`Email`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EmailAddress` | `string` | Optional | The user's email address. |
| `IsVerified` | `bool?` | Optional | Indicates whether the email address has been verified. |
| `IsDefault` | `bool?` | Optional | Indicates whether this email address is the user's default contact email. |
| `LastUpdatedDateTime` | `string` | Optional | The date and time when the email address was last updated, typically in ISO 8601 format. |

## Example (as JSON)

```json
{
  "emailAddress": "emailAddress4",
  "isVerified": false,
  "isDefault": false,
  "lastUpdatedDateTime": "lastUpdatedDateTime4"
}
```

