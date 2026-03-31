
# Phone Number

Represents a phone number and related metadata for a user.
Contains the phone number value, type, verification status, default flag, and last updated timestamp.
Used to store and manage user contact information for notifications, authentication, and communication purposes.

## Structure

`PhoneNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The user's phone number. |
| `Type` | `string` | Optional | The type of phone number (e.g., "Mobile", "Home", "Work"). |
| `IsDefault` | `bool?` | Optional | Indicates whether this phone number is the user's default contact number. |
| `IsVerified` | `bool?` | Optional | Indicates whether the phone number has been verified. |
| `LastUpdatedDateTime` | `string` | Optional | The date and time when the phone number was last updated, typically in ISO 8601 format. |

## Example (as JSON)

```json
{
  "number": "number0",
  "type": "type2",
  "isDefault": false,
  "isVerified": false,
  "lastUpdatedDateTime": "lastUpdatedDateTime2"
}
```

